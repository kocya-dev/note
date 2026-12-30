# 5. 実現方法と CI

## 全体の流れ

```mermaid
flowchart TD
  A["1. 対象を絞る"] --> B["2. 仕様書を書く"]
  B --> C["3. モデルを書く"]
  C --> D["4. 検査する"]
  D -->|成り立つ| G["5. 実装で再生する"]
  G -->|一致する| H["6. CI に入れる"]
  D -->|反例が出た| E["原因を決めて直す<br>(仕様書、モデル、実装)"]
  G --->|食い違う| E
```

直した後は、直したところからやり直します。原因の見分け方は、下の「反例が出たら」に書きます。

## 進め方

### 1. 対象を絞る

1 つの状態と、それを読み書きする処理だけを選びます。最初の目安は、状態変数が 5 個以内、遷移が 10 個以内、不変条件が 1〜3 個です。

### 2. 仕様書を書く

[3 章](./03-specification.md)のひな形を使います。

### 3. モデルを書く

- まず正常な流れを `run` で書き、モデルが動くことを確かめます。
- 次に、失敗、停止、再試行の遷移を足します。これらを省くと、見つかるはずの問題も出ません。
- 検査の範囲(`..._mc.qnt`)と、再生用の手順(`..._replay.qnt`)は、モデル本体と別のファイルにすると、本体を読みやすく保てます。

### 4. 検査する

速いものから順に使います。

1. `quint typecheck`: 保存するたび
2. `quint test` と `quint run`: 遷移を書き換えるたび
3. `quint verify --backend=tlc`: ひと区切りごと

状態が多すぎて終わらないときは、次の順に試します。

1. 値の範囲を小さくする。項目 1〜2 件、時刻 3 まででも、割り込みの問題の多くは現れます。
2. 性質に関係しない遷移を外した `step` を、性質ごとに作る。
3. 性質に影響しない変数を、モデルから除く。
4. 広い範囲は `quint run` の無作為な手順で補う。

絞った範囲は必ず書き残します。それが「検証済み」と言える範囲です。

### 反例が出たら

すぐに直さず、どこが誤っているかを決めます。

| 原因 | 見分け方 | すること |
| --- | --- | --- |
| モデルの誤り | 実装では起きない手順が含まれる | モデルを直す |
| 仕様や不変条件の誤り | 手順も結果も、意図どおりである | 仕様書を直し、理由を残す |
| 設計や実装の不具合 | 実装でも同じ手順で起きる | 実装とモデルを直し、手順を `run` に残す |

### 5. 実装で再生する

- 無作為な手順と、過去の不具合の手順の両方を再生します。
- 最後だけでなく、1 手ごとに比べます。どの操作で食い違ったかが分かります。
- 再生が示すのは**モデルと実装が一致すること**だけです。モデルに不具合があり、実装にも同じ不具合があれば、再生は成功します。4 の検査と必ず組み合わせます。

### 6. CI に入れる

2 つのジョブに分けると、失敗の意味が分かりやすくなります。

```yaml
name: PR Checks (Formal)

on:
  pull_request:
    paths:
      - 'src/**'
      - 'spec/**'
      - 'formal/**'
      - 'package.json'
      - 'package-lock.json'
      - '.github/workflows/pr-checks-formal.yml'

permissions:
  contents: read

jobs:
  model:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: '24'
          cache: npm
      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: '21'
      - uses: actions/cache@v6
        with:
          path: ~/.quint
          key: quint-${{ runner.os }}-${{ hashFiles('package-lock.json') }}
      - run: npm ci
      - run: npm run formal:model

  replay:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: '24'
          cache: npm
      - run: npm ci
      - run: npm run formal:replay
```

`formal:model` と `formal:replay` は、自分で用意する npm スクリプトです。repo-watcher では [formal/run.mjs](https://github.com/kocya-dev-org/repo-watcher/blob/main/formal/run.mjs) にまとめています。

## CI で見るもの

### 失敗したとき

| 失敗したもの | 意味 | 最初に見るもの |
| --- | --- | --- |
| `typecheck` | モデルの書き間違い | エラーの行 |
| `quint test` | 決まった手順の結果が変わった | 名前の付いた手順と、その不具合の記録 |
| 全状態の検査 | 不変条件が破れた | 反例の最後の 2〜3 手 |
| 実装での再生 | 実装とモデルが食い違った | 食い違った手と、その遷移の仕様 |
| 時間切れ | 状態が増えすぎた | 前回からの状態数の変化 |

**動作を意図して変えたときは、再生の失敗が正常です。** 仕様書、モデル、期待する結果を、実装と同じ PR で直します。

### 成功したときも見るもの

成功は、検査した範囲と条件の中でしか意味を持ちません。

- **全状態を調べ終えたか**: TLC の出力に `0 states left on queue` があるか。repo-watcher では、これがなければ失敗にしています。
- **状態数**: 急に減っていれば、遷移が起きなくなった疑いがあります。急に増えていれば、時間切れが近づいています。
- **起きてほしい状態に着けるか**: `quint run --observation=名前` を CI に入れると、空振りを見つけられます。
- **PR の差分**: 不変条件が弱められていないか。範囲の値が小さくされていないか。`expect` が理由なく変わっていないか。

参考として、repo-watcher の検査の状態数を示します(2026 年 12 月 30 日に実行。4 コアの環境で、全体で約 30 秒)。

| 検査 | 状態数 |
| --- | --- |
| 通知の漏れなど | 737,906 |
| バッジの数など | 41,088 |
| PAT の保存(割り込みあり) | 177,338 |
| PAT の保存(割り込みなし) | 239 |

### 設定で気をつけること

- **必須チェックと `paths` を一緒に使わない**: `paths` に当てはまらない PR ではワークフローが動かず、必須チェックは「Pending」のまま[マージできなくなります](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)。必須にするなら、ワークフローは常に動かし、ジョブの条件で省きます。
- **PR では乱数の種を固定する**: 無関係な PR が、たまたま失敗することを防ぎます。種を変えて広く試すのは、定期実行に分けます。
- **Quint の版を固定する**: 検査器の版も一緒に変わるためです。上げるときは、それだけの PR にします。
- **検査器をキャッシュする**: 取得の時間と、取得の失敗を減らせます。

## 続けるための決まり

- 動作を変える PR では、仕様書、モデル、実装を一緒に直す。
- 見つかった不具合は、手順を `run` に残し、直した後の期待に書き換える。
- 省いたことと検査の範囲を、`formal/README.md` に書く。
- 保守の手間に見合わなくなったモデルは、範囲を狭めるか、やめる。古いまま残すと、誤った安心につながる。
