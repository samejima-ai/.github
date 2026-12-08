<!--
  samejima-ai の全リポジトリ共通の PR の型（自分の型を持つリポジトリはそちらが優先）。
  上半分 = 人が見る図・表・画像。下半分の <details> = AI が読むテキスト。
  使わない節は消してよい。このような HTML コメントは描画されないので残してよい。
-->

**Before:** <!-- 変える前、人から見てどうだったか（1〜2 行） -->

**After:** <!-- 変えた後、人から見てどうなるか（1〜2 行） -->

## 1. 一目で：<!-- 変更の種類（UI／UX／仕様／方針／哲学／フロー／データ／権限／言葉／速さ／不具合／削除／自動化／外部・費用／道具／AI／書類）と、何が変わったか。どの種類にも証拠を 1 つ（UI = 本番の写し、UX = 操作の動画、速さ = 本番の実測、哲学 = 判断が変わる例 2 つ…） -->

<!-- 1 枚目だけで変化が分かる図（1〜4 枚・1 枚の箱は 15 個まで）。
     構成 = flowchart+subgraph / 前後 = subgraph Before・After / 順番 = sequenceDiagram /
     数 = xychart-beta / 割合 = pie / 段取り = gantt / DB = erDiagram / 状態 = stateDiagram-v2
     箱の字の ( ) : は "…" で囲む、改行は <br/>、classDef に color:#000 -->

```mermaid
flowchart LR
    subgraph before["Before"]
        b1["今まで"]
    end
    subgraph after["After"]
        a1["🆕 これから"]
    end
    before ==> after

    classDef add fill:#d3f9d8,stroke:#2f9e44,color:#000
    classDef gone fill:#f1f3f5,stroke:#868e96,color:#495057,stroke-dasharray:4 3
    class a1 add
    class b1 gone
```

<!-- 本番画面の写し（画面に出る変更は必須）。Before = 着手時の本番、After = 本番に出た後の本番（後から足す）。
     上げ方 = gh pr edit 番号 --attach before.png（gh v2.99.0 以上）か、ブラウザで PR のコメント欄に上げる。PNG か JPEG。
     画面に出ない変更はこの表を消して「画面の変化なし」と 1 行 -->
| Before（本番） | After（本番） |
|:--:|:--:|
| <img width="360" alt="before" src=""> | <img width="360" alt="after" src=""><br>⏳ 本番に出た後に足す |

## 2. 変更ファイルの地図

記号：🆕 追加 ✏️ 変更 🗑️ 削除 🔀 移した

| 場所 | ファイル | 何をしたか |
|:--|:--|:--|
| | | |

## 3. 検査の結果

| 検査 | 結果 | 一言 |
|:--|:--:|:--|
| | ⚪ | |

<!-- 🟢 通過 / 🟡 警告 / 🔴 失敗 / ⚪ 未実行 -->

## 4. 残っている作業・確認してほしい点

- [ ]

<details>
<summary>🤖 AI 向けの詳細（承認の出所・全変更・検証の生ログ・戻し方）</summary>

### 承認の出所

<!-- 人の承認が要る変更の時だけ（発話の日時と場所、または Issue） -->

### 何を変えたか（全文）

### 検証の生ログ

```
```

### 戻し方

</details>
