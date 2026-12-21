---
title: CoworkerでのDistiller SQL クエリの実行
description: Coworkerで読み取り専用のDistiller SQL クエリを実行する方法、実行制限について理解する方法、クエリの結果と失敗をトラブルシューティングする方法について説明します。
keywords: Coworker、クエリの実行、SQL、クエリサービス、読み取り専用クエリ
solution: Experience Platform,Real-Time Customer Data Platform,CX Enterprise
source-git-commit: 3980114b9b65cd13f514f82d732baac233753b3f
workflow-type: tm+mt
source-wordcount: '697'
ht-degree: 2%
---
# CoworkerでのDistiller SQL クエリの実行

>[!AVAILABILITY]
>
>Execute Distiller SQL Queryは、2027年2月1日（PT）まで制限付きで利用できます。 それまでにアクセスが必要な場合は、アカウントチームにお問い合わせください。

Adobe Experience Platformのデータに関する質問に答えるには、Adobe CX Enterprise Coworkerで質問します。 SQLを確認し、Distiller SQL クエリを実行を使用して、同じ会話で答えを取得できます。 Execute Distiller SQL Queryは、Query Serviceで読み取り専用クエリを実行します。

例えば、「自分の`web_events` データセットに含まれるレコードの数は？」と尋ねます。 Coworkerが生成するSQLを確認し、Coworkerに実行を依頼します。 クエリは、データセット内のレコードの合計数を含む1つの行を返します。

## サポートされるステートメント {#read-only}

Execute Distiller SQL Queryは、リクエストごとに1つの`SELECT`または`WITH ... SELECT` ステートメントを受け入れます。 データを書き込んだり変更したりするステートメントや、複数のステートメントを含むリクエストは拒否されます。

| 声明 | 対応 |
| --- | --- |
| `SELECT` | はい |
| `WITH` （共通テーブル式）の後に`SELECT`が続きます | ○ |
| `INSERT` | × |
| `CREATE TABLE AS SELECT` （CTA） | × |
| `DROP` | × |
| データを記述または変更するその他のステートメント | × |
| 1回のリクエストで複数のステートメントを返す | × |

Execute Distiller SQL Queryは、書き込みや大きな書き出しをサポートしていません。 クエリの結果をExperience Platform データセットとして保存するには、[&#x200B; クエリの結果から出力データセットを生成](https://experienceleague.adobe.com/ja/docs/experience-platform/query/ui/create-datasets)を参照してください。

## 制限 {#limits}

Distiller SQL クエリを実行するには、次の制限が適用されます。

### ランタイム {#runtime}

同僚は、クエリの結果を最大10分待ちます。 クエリがそのタイムアウトに達した場合、Coworkerは結果を返さずに接続を閉じます。 タイムアウトだけでは、クエリサービスがクエリをキャンセルしたかどうかを確認できません。

実行時間を短縮するには、フィルターを追加するか、日付範囲を絞り込むか、必要な列のみを選択します。

Distiller SQL Queryを実行するウォーム インタラクティブ Query Service クラスターで実行します。無視できるコストで実行します。 オーディエンスを作成し、スケジュールされた各オーディエンスの更新を実行すると、Data Distiller コンピューティング時間が使用されます。

### 結果サイズ {#result-size}

クエリを絞り込む際、[SQL データ準備](../data-management/sql-data-prep.md) スキルでは、最大5行までプレビューできます。 「Distiller SQL クエリを実行」でクエリを実行する場合、結果には次の制限が適用されます。

| 設定 | 値 |
| --- | --- |
| デフォルトの行制限 | 1,000行 |
| 最大行数 | 10,000行 |

クエリが制限を超える結果行を生成する場合、Coworkerはその制限までの行のみを返します。 制限と同じ数の行を持つ結果は、まだ完了できます。

一致するレコードの合計数が必要な場合は、同じフィルターで`COUNT(*)` クエリを実行するようにCoworkerに依頼します。 カテゴリ別の合計を表示するには、データを`GROUP BY`で集計します。 個々のレコードを検査するには、フィルターを使用してクエリを絞り込みます。 クエリの結果をデータセットとして保存するには、[&#x200B; クエリの結果から出力データセットを生成](https://experienceleague.adobe.com/ja/docs/experience-platform/query/ui/create-datasets)を参照してください。

### 同時実行 {#concurrency}

Distiller SQL Queryを実行し、Query Service UIがサンドボックスのインタラクティブセッションプールを共有します。 いずれかのインターフェイスからのクエリでは、使用可能なすべてのセッションを使用できます。

プールがいっぱいになっている場合、同僚は自動的に1回待機して再試行します。

## データアクセスと権限 {#data-access}

Adobe Experience Platformでアクセスする権限を既に持っているデータのみをクエリできます。

## SQL実行のトラブルシューティング {#troubleshoot}

クエリが失敗した場合、または返される行が予想よりも少ない場合は、このテーブルを使用します。

| 問題 | 原因 | 必要なアクション |
| --- | --- | --- |
| 共同作業者がSQL文を拒否する | リクエストに複数のステートメントまたはサポートされていないステートメントが含まれています。 | クエリを1つの`SELECT`または`WITH ... SELECT` ステートメントとして書き換えます。 [&#x200B; サポートされているステートメント &#x200B;](#read-only)を参照してください。 |
| 同僚が結果を返さずに10分後にタイムアウトする | 同僚が待機制限に達し、接続を閉じました。 | 修正されたクエリを実行する前に、フィルターを追加したり、日付範囲を絞り込んだり、より少ない列を選択したりします。 |
| 予想よりも少ない行を受け取ります | クエリで生成された行の数が、[結果の制限](#result-size)で許可されている行を超えている可能性があります。 | 合計については、同僚に対し、`COUNT(*)`と同じフィルターを持つ一致するレコードをカウントするように依頼します。 個々のレコードを検査するには、クエリを絞り込みます。 |
| セッション プールがいっぱいのため、クエリは失敗します | すべてのインタラクティブセッションは使用中です。 | クエリを後でもう一度実行します。 |

## 関連情報 {#related-information}

関連する同僚のワークフローについては、次のガイドを参照してください。

- [SQLを使用したデータの準備と管理](../data-management/sql-data-prep.md)
- [CoworkerでSQLを使用してオーディエンスを作成する](../audiences/create-audience.md)
