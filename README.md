# PowerPlatform-PowerApps-PowerAutomate-ParentAndChildrenFlows

Power Apps から Power Automate の親子フローを呼び出すサンプルです。同期と非同期の 2 つの方式を、1 つの画面で比べられます。

## 導入

1. [Solutions/ParentChildrenFlows_1_1_0_0.zip](Solutions/ParentChildrenFlows_1_1_0_0.zip) を Power Apps の [ソリューション] でインポートします。途中で Microsoft Dataverse の接続を選択します。
2. 4 つのフローがオンになっていることを確認します。
3. アプリ `親子フロー呼び出し` を開きます。

1.0.0.0 から更新する場合、以前の行の `処理の状態` は空のままです。

## 方式の選び方

| | 同期 | 非同期 |
| :--- | :--- | :--- |
| 結果の受け取り方 | フローの戻り値 | Dataverse の行 |
| 実行できる時間 | 2 分以内 | 30 日以内 |
| 実行中のアプリ | 応答を待つ | ほかの操作ができる |
| 必要なもの | フローだけ | 結果を書き込むテーブルと、終わったことを確認する処理 |

- 数秒から数十秒で必ず終わり、結果をすぐに使う処理には、同期を選びます。
- 2 分を超える可能性がある処理や、終わるまでの時間がデータの件数で変わる処理には、非同期を選びます。

同期の 2 分は、応答アクションを含むフローが応答を返すまでの制限です。時間の制限は、[自動化フロー、スケジュールされたフロー、インスタント フローの制限](https://learn.microsoft.com/ja-jp/power-automate/limits-and-config)に記載されています。

## 処理の流れ

### 同期

```mermaid
sequenceDiagram
    participant A as アプリ
    participant P as 親フロー
    participant C as 子フロー
    A->>P: 呼び出す
    P->>C: 呼び出す
    C-->>P: 開始と終了の日時を返す
    P-->>A: 親と子の日時を返す
```

### 非同期

```mermaid
sequenceDiagram
    participant A as アプリ
    participant P as 親フロー（非同期）
    participant D as 実行結果（非同期）
    participant C as 子フロー（非同期）
    A->>P: キーを渡して呼び出す
    P->>D: 行を作る (実行中)
    P->>C: 行の ID を渡して呼び出す
    loop 3 秒おき、最長 60 秒
        A->>D: キーで行を確認する
    end
    C->>D: 子フローの日時を書き込む
    C-->>P: 結果 (成功または失敗) を返す
    P->>D: 終了日時と状態を書き込む (完了または失敗)
```

- 非同期になるのは、アプリと親フローの間です。親フローは、子フローの応答を待ちます。
- 子フローは、失敗したときも応答を返します。応答せずに失敗すると、親フローが間隔を空けて子フローを何度も呼び出し、結果が決まるまでに時間がかかるためです。
- アプリは、60 秒待っても終わらない場合に確認をやめます。フローは動作を続けるので、更新アイコンで後から確認できます。

## テーブル

`実行結果（非同期）` (`pcf_result`) に、呼び出しごとの結果を記録します。

| 列 | 内容 |
| :--- | :--- |
| ID | アプリが渡したキー |
| 処理の状態 | 実行中、完了、失敗 |
| 親フロー開始日時、親フロー終了日時 | 親フローが書き込む日時 (UTC) |
| 子フロー開始日時、子フロー終了日時 | 子フローが書き込む日時 (UTC) |

ビュー `実行中の実行結果（非同期）` と `失敗の実行結果（非同期）` で、状態ごとに確認できます。

## ファイル

| パス | 内容 |
| :--- | :--- |
| `Solutions/ParentChildrenFlows_1_1_0_0.zip` | ソリューション |
| `Solutions/src` | ソリューションを展開したソース |
| `Solutions/ParentChildrenFlows_1_0_0_0.zip` | 以前のバージョン |
| `Images` | 1.0.0.0 の画面 |

---

Copyright (c) 2024 YA-androidapp(https://github.com/yzkn) All rights reserved.
