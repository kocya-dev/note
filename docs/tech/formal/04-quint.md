# 4. Quint でできること

## Quint とは

[Quint](https://quint.sh/) は、実行できる仕様を書くための言語です。TLA+ と同じ理論(時相論理 TLA)に基づき、書き方を普通のプログラミング言語に近づけています。

TypeScript のプロジェクトで使いやすい理由は次のとおりです。

- npm で入り、`package.json` で版を固定できる。
- 型検査があり、書き方が TypeScript に近い。VS Code の拡張もある。
- 実行の記録を JSON で出せるので、Vitest などのテストから読める。

ただし、Quint は TypeScript のコードを検査する道具ではありません。**`.qnt` に書いたモデルを検査します。** 実装との一致は、別に確かめます。

## できること

| したいこと | コマンド | 分かること |
| --- | --- | --- |
| 文法と型を調べる | `quint typecheck` | 書き間違い、変数の更新漏れ |
| 対話しながら試す | `quint` | 式や遷移の結果 |
| 決まった手順を確かめる | `quint test` | 書いた手順(`run`)が期待どおりか |
| 無作為に試す | `quint run` | 試した手順で不変条件が破れないか。速い |
| 有界モデル検査 | `quint verify` | 決めた手数まで破れないか(Apalache) |
| 全状態の検査 | `quint verify --backend=tlc` | 到達できる全状態で破れないか(TLC) |
| 起きてほしい状態に着くか調べる | `quint run --observation=名前` | その状態に至る手順の例 |
| 実装のテスト用に手順を出す | `quint run --mbt --out-itf=...` | JSON(ITF 形式)のトレース |

### 難しいこと

- **活性の検査**: `--temporal` で指定できますが、[シミュレーターでは使えず、対応も部分的](https://quint.sh/docs/what-does-quint-do)です。
- **実装の証明**: できません。トレースの再生で、一致の確からしさを高めます。
- **大きな状態空間**: 値の範囲を絞るか、性質ごとにモデルを分ける必要があります。

## 準備

```sh
npm install --save-dev @informalsystems/quint
npx quint --version
```

- `quint verify` には Java 17 以上が必要です。初回に検査器を GitHub から取得します。
- `quint run` と `quint test` は、既定では Rust 製の実行部を GitHub から取得します。取得できない環境では `--backend=typescript` を付けます。

## 例題: 消える通知

repo-watcher の KG-23 を小さくした例です。通知を保存する処理と、popup が既読の通知を片付ける処理が、同じ保存領域を使います。

### モデルを書く

`inbox.qnt`:

```text
module inbox {
  /// 検査する範囲を有限にするための上限
  pure val MAX_ID = 3

  // 状態
  var stored: Set[int]      // 保存されている通知
  var read: Set[int]        // 既読にした通知
  var nextId: int           // 次に届く通知の番号
  var popup: { phase: str, copy: Set[int] }  // popup が読んだ写し

  action init = all {
    stored' = Set(),
    read' = Set(),
    nextId' = 1,
    popup' = { phase: "idle", copy: Set() },
  }

  /// IN-T01 通知が届き、保存される
  action receive = all {
    nextId <= MAX_ID,
    stored' = stored.union(Set(nextId)),
    nextId' = nextId + 1,
    read' = read,
    popup' = popup,
  }

  /// IN-T02 利用者が既読にする
  action markRead = {
    nondet id = stored.oneOf()
    all {
      read' = read.union(Set(id)),
      stored' = stored,
      nextId' = nextId,
      popup' = popup,
    }
  }

  /// IN-T03 popup が保存領域を読む
  action popupRead = all {
    popup.phase == "idle",
    popup' = { phase: "loaded", copy: stored },
    stored' = stored,
    read' = read,
    nextId' = nextId,
  }

  /// IN-T04 popup が、読んだ写しから既読を除いて書き戻す
  action popupWrite = all {
    popup.phase == "loaded",
    stored' = popup.copy.exclude(read),
    popup' = { phase: "idle", copy: Set() },
    read' = read,
    nextId' = nextId,
  }

  action step = any { receive, markRead, popupRead, popupWrite }

  /// IN-I01 届いた通知は、既読にするまで残る
  invariant noLostNotification =
    1.to(nextId - 1).forall(id => stored.contains(id) or read.contains(id))

  /// 確認用。通知が片付いた状態にたどり着けるか
  observation cleaned = nextId > 1 and stored == Set()

  run lostNotificationTest = init
    .then(popupRead).then(receive).then(popupWrite)
    .expect(not(noLostNotification))
}
```

読み方は次のとおりです。

| 書き方 | 意味 |
| --- | --- |
| `x' = 式` | 次の状態での `x` の値 |
| `all { ... }` | すべてを満たすときに起きる 1 ステップ |
| `any { ... }` | どれか 1 つが起きる。どれが起きるかは決めない |
| `nondet x = S.oneOf()` | 集合 `S` のどれか 1 つを選ぶ。どれを選ぶかは決めない |
| `invariant` | すべての状態で成り立つべき条件 |
| `observation` | どこかで成り立ってほしい状態 |
| `run` | 決まった手順のテスト |

### 検査する

```sh
npx quint typecheck inbox.qnt
npx quint verify --backend=tlc inbox.qnt
```

不変条件が破れ、次の反例が出ます(読みやすく整えています)。

| 手 | 起きたこと | `stored` | popup の写し | 次の番号 |
| --- | --- | --- | --- | --- |
| 1 | 初期状態 | `{}` | なし | 1 |
| 2 | `popupRead`: popup が読む | `{}` | `{}` | 1 |
| 3 | `receive`: 通知 1 が保存される | `{1}` | `{}` | 2 |
| 4 | `popupWrite`: 古い写しを書き戻す | `{}` | なし | 2 |

通知 1 は、既読にしていないのに消えました。

### 直して検査し直す

読み取りから書き込みまでをロックの中で行うことにします。間に割り込めなくなるので、`popupRead` と `popupWrite` を 1 つの遷移にまとめ、`step` と `run` も合わせて直します。モジュール名は `inbox_fixed` とし、`inbox_fixed.qnt` に保存します。

```text
  /// IN-T03 popup が、ロックの中で最新の状態を読み、既読を除いて書く
  action popupPrune = all {
    stored' = stored.exclude(read),
    read' = read,
    nextId' = nextId,
    popup' = popup,
  }

  action step = any { receive, markRead, popupPrune }
```

```sh
npx quint verify --backend=tlc inbox_fixed.qnt
```

今度は、到達できる 40 状態のすべてで不変条件が成り立ちます。TLC の出力の `40 distinct states found, 0 states left on queue` は、調べ残しがないことを示します。

ここで確かめたのは、「**ロックが本当に働くなら**、通知は消えない」ことです。実装がロックを取っているかは、実装の側で確かめます。逆に、最初からこの形でモデルを書いていたら、不具合には気づけませんでした。

### 空振りでないことを確かめる

遷移の条件を厳しくしすぎると、何も起きないモデルになり、不変条件はいつでも成り立ってしまいます。起きてほしい状態に着けるかも確かめます。

```sh
npx quint run --observation=cleaned inbox_fixed.qnt
```

着けない場合、このコマンドは失敗します。

## 実装で再生する

モデルが作った手順を実装で動かし、1 手ごとに状態を比べます。この方法を**モデルベーステスト**と呼びます。

`inbox.ts`(実装):

```typescript
export type Storage = { stored: number[]; read: number[] };

export class Inbox {
  storage: Storage = { stored: [], read: [] };

  receive(id: number) {
    this.storage.stored = [...this.storage.stored, id];
  }
  markRead(id: number) {
    this.storage.read = [...new Set([...this.storage.read, id])];
  }
  popupPrune() {
    this.storage.stored = this.storage.stored.filter((id) => !this.storage.read.includes(id));
  }
}
```

トレースを 100 本作ります。`--mbt` を付けると、起きた遷移の名前と、選ばれた値も記録されます(実験的な機能です)。

```sh
mkdir -p traces
npx quint run --mbt --seed=1 --max-samples=100 --n-traces=100 \
  --out-itf='traces/{seq}.itf.json' inbox_fixed.qnt
```

`replay.test.ts`(再生用のテスト):

```typescript
import assert from 'node:assert/strict';
import { readdirSync, readFileSync } from 'node:fs';
import { test } from 'node:test';
import { Inbox } from './inbox.ts';

// ITF では整数が { "#bigint": "1" }、集合が { "#set": [...] } になる
const int = (v: any) => Number(v['#bigint']);
const ints = (v: any) => v['#set'].map(int).sort();

for (const file of readdirSync('traces')) {
  test(file, () => {
    const { states } = JSON.parse(readFileSync(`traces/${file}`, 'utf8'));
    const inbox = new Inbox();
    states.forEach((state: any, i: number) => {
      const action = state['mbt::actionTaken'];
      const picks = state['mbt::nondetPicks'];
      if (action === 'receive') inbox.receive(int(states[i - 1].nextId));
      else if (action === 'markRead') inbox.markRead(int(picks.id.value));
      else if (action === 'popupPrune') inbox.popupPrune();
      else assert.equal(action, 'init');

      // 1 手ごとに、実装の状態とモデルの状態を比べる
      assert.deepEqual([...inbox.storage.stored].sort(), ints(state.stored), `${i} 手目 ${action}`);
      assert.deepEqual([...inbox.storage.read].sort(), ints(state.read), `${i} 手目 ${action}`);
    });
  });
}
```

Node.js 22.18 以上なら、そのまま実行できます。

```sh
node --test replay.test.ts
```

100 本とも成功します。`popupPrune` の `!` を消して既読と未読を取り違えると、「3 手目 popupPrune」のように、食い違った場所を示して失敗します。

この例の実装には `await` がなく、割り込みは起きません。実際のコードでは、保存や通信を模擬に替え、1 操作ずつ進められるようにして、モデルと同じ順序を作ります。repo-watcher の [gatedChrome.ts](https://github.com/kocya-dev-org/repo-watcher/blob/main/formal/replay/gatedChrome.ts) が、その例です。

TypeScript 用のライブラリ [@firfi/quint-connect](https://www.npmjs.com/package/@firfi/quint-connect) を使う方法もあります。Quint の開発元とは別の作者によるもので、repo-watcher では使っていません。

## さらに学ぶ

- [Quint の公式文書](https://quint.sh/docs/getting-started)
- [Quint のモデル検査器の説明](https://quint.sh/docs/model-checkers)
- [Learn TLA+](https://learntla.com/): 考え方は Quint にもそのまま使えます
