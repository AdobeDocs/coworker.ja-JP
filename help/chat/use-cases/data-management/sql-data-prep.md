---
title: SQLを使用したデータの準備と管理
description: Data Distillerを使用して、CoworkerでSQL クエリを生成、プレビュー、最適化、トラブルシューティング、スケジュールする方法について説明します。
keywords: パートナー，SQL, Data Distiller, Query Service, SQL データの準備，クエリのスケジュール設定
solution: Experience Platform,CX Enterprise
source-git-commit: dbf7fcb4bef28ceee19b5e30feef5ff50ecb0988
workflow-type: tm+mt
source-wordcount: '1091'
ht-degree: 3%
---
# SQLを使用したデータの準備と管理

Adobe CX Enterprise Coworkerの自然言語プロンプトを利用して、SQLでAdobe Experience Platformデータを準備および管理できます。 SQL データ準備を使用して、会話で[Data Distiller](https://experienceleague.adobe.com/ja/docs/experience-platform/query/data-distiller/overview) クエリを生成、プレビュー、最適化、トラブルシューティング、スケジュールします。

>[!AVAILABILITY]
>
>CoworkerのSQL データ準備は、制限付き可用性で利用できます。

## 前提条件 {#prerequisites}

CoworkerでSQL データ準備を使用する前に、次のことを確認してください。

- Data Distillerの使用権限。
- 共同作業者へのアクセス：

## 基本を学ぶ {#get-started}

最初に、Coworkerを開き、達成したいSQL タスクまたは結果を説明する自然言語リクエストを入力します。

リクエストで使用するデータセットを特定できます。 タスクを完了するために追加情報が必要な場合は、続行する前にフォローアップで質問することができます。

CoworkerがSQLを生成または更新した後、会話を続行して結果をプレビューしたり、クエリを調整したり、保存したり、繰り返し実行のためにスケジュールしたりできます。

Coworker インターフェイスの使用に関するガイダンスについては、[Coworker UI ガイド &#x200B;](https://experienceleague.adobe.com/en/docs/coworker/content/chat/ui-guide)を参照してください。

## サポートされている機能 {#supported-capabilities}

SQL データ準備は、次のタスクに使用できます。

| 機能 | 説明 |
| --- | --- |
| **SQL オーサリング** | 実行するデータ操作の自然言語説明からSQLを生成します。 |
| **SQL最適化** | 既存のData Distillerクエリを分析し、意図した結果を維持しながらパフォーマンスを向上させるために最適化します。 |
| **SQL エラーの診断と修正** | 既存のSQL クエリのエラーを診断し、根本原因を説明し、修正されたSQLを生成します。 |
| **クエリのスケジュール設定とアラート** | 繰り返し実行するクエリを保存してスケジュールし、サポートされるクエリアラートを設定します。 |

## SQL クエリの準備と管理 {#work-with-sql-data-preparation}

同じ同僚との会話でSQL データ準備機能を組み合わせてクエリを調整し、定期的な実行のためにスケジュールします。

例えば、次のことができます。

1. 目的の結果を記述して、SQLを生成します。
2. クエリ結果をプレビューします。
3. 生成されたSQLに関するクエリを絞り込んだり、質問したりできます。
4. クエリを保存します。
5. 繰り返し実行するクエリをスケジュールし、アラートを設定します。

同僚は、適切なデータセットの特定やスケジュールのタイムゾーンの確認など、追加の情報が必要な場合、フォローアップで質問することができます。

クエリのプレビューでは、最大5行が返されます。 Experience Platformで直接クエリを実行して操作するには、[&#x200B; クエリエディターUI ガイド &#x200B;](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/user-guide)を参照してください。

<!-- To run a read-only query and retrieve more rows in Coworker, use [Execute Query](../data-insights/sql-execution.md). -->

SQL クエリ結果の5行のプレビューと、クエリをテンプレートとして保存したり、定期的な実行のためにスケジュールしたりするオプションを示す![同僚の応答](../../assets/sql-data-prep/query-preview.png)

### 自然言語からSQLを生成する {#generate-sql}

達成したい結果またはデータ変換を記述し、対応するSQLを生成するようにCoworkerに依頼します。

適切なデータからSQLを生成するために、チームメンバーは関連するデータセットを特定し、検証することができます。 リクエストで適切なデータセットを特定するのに十分な情報が提供されない場合、続行する前にフォローアップで質問することができます。

次に例を示します。

> こんにちは！ test_luma_web_events_1000を使用して、顧客エンゲージメントをイベントタイプ別に要約します。 イベントタイプ、イベントの合計、ユニーク顧客を表示します。 イベントタイプごとに1行を返し、ユニークな顧客で最も高い顧客から最も低い顧客まで結果を並べ替えます。

Coworkerは生成されたSQLを返し、クエリを実行して結果をプレビューできます。

![同僚の応答は、イベントの種類ごとに顧客エンゲージメントを要約するために生成されたSQLを示し、その後、合計イベントと一意の顧客のテーブルのプレビューと結果の分析を示します。](../../assets/sql-data-prep/authoring-result.png)


### 既存のSQLの最適化 {#optimize-sql}

目的の結果を変更せずに既存のData Distiller クエリのパフォーマンスを向上させるには、CoworkerにSQLの最適化を依頼します。

Coworkerに変更の説明を依頼し、元のSQLと最適化されたSQLを比較し、検証またはクエリ計画の情報を提供できます。

次に例を示します。

> まったく同じ結果を維持しながら、次のクエリをData Distillerのパフォーマンスに最適化します。 変更した内容と、最適化されたクエリが論理的に同等である理由を説明します。
>
> ```sql
> SELECT
>         p.customer_id,
>         p.first_name,
>         p.last_name,
>         p.loyalty_status,
>         COUNT(o.order_id) AS total_orders,
>         SUM(CAST(o.order_total AS DOUBLE)) AS total_revenue
> FROM test_luma_profiles_1000 p
> INNER JOIN test_luma_orders_1000 o
>         ON p.customer_id = o.customer_id
> GROUP BY
>         p.customer_id,
>         p.first_name,
>         p.last_name,
>         p.loyalty_status
> ORDER BY total_revenue DESC;
> ```
>
> 完全な応答、特に元のSQL、最適化されたSQL、同等の説明、およびEXPLAIN/検証結果を送信します。

指定されたクエリが既に最適化されている場合、変更が必要ないと判断し、その評価を説明できます。

![同僚の応答は、最適化のために既存のSQL クエリを分析し、クエリ計画の結果と等価評価を使用して、変更が必要ないことを説明しています。](../../assets/sql-data-prep/optimize-query.png)

SQL オーサリング機能を通じて生成されたSQLは、既に最適化されています。 最適化のために新しく生成されたSQLを別途送信する必要はありません。

SQL構文とサポートされているコマンドについては、[&#x200B; クエリサービス SQL リファレンス &#x200B;](https://experienceleague.adobe.com/en/docs/experience-platform/query/sql/overview)を参照してください。

### SQL エラーの診断と修正 {#diagnose-sql-errors}

既存のクエリが失敗した場合は、Coworkerに原因の特定とSQLの修正を依頼します。

Coworkerは、クエリを分析し、エラーの原因を特定し、問題を説明し、修正されたSQLを提供します。

次に例を示します。

> こんにちは！ 次のクエリは失敗しています。 エラーを診断し、根本原因を説明し、修正されたクエリを提供します。
>
> ```sql
> SELECT
>         o.order_id,
>         o.product_id,
>         p.product_name,
>         o.order_total
> FROM test_luma_orders_1000 o
> JOIN test_luma_product_catalog_1000 p
>         ON o.productid = p.productid;
> ```
>
> 修正されたクエリでは、両方のデータセットの適切な製品ID フィールドを使用する必要があります。

Coworkerがクエリを修正したら、クエリを実行して結果をプレビューするように依頼します。

![同僚の応答が、誤ったproduct ID フィールド名によって発生したSQL クエリ エラーを診断し、product_id フィールドを使用する修正されたSQLを提供しています。](../../assets/sql-data-prep/diagnose-error.png)

### クエリのスケジュール設定とアラートの設定 {#schedule-queries}

クエリを生成、修正、またはプレビューした後、会話を続行してクエリを保存し、繰り返し実行するようにスケジュールします。

次に例を示します。

> このクエリを毎日6:00 AMに実行するようにスケジュールします。 クエリが失敗した場合のアラートの設定。

必要な情報が見つからないか、あいまいな場合は、スケジュールを作成する前にフォローアップで質問します。 例えば、要求された実行時間に関連付けられたタイムゾーンを確認するように求めることができます。

必要なスケジュールの詳細を確認すると、Coworkerは、保存されたクエリテンプレート、スケジュール、タイムゾーン、ステータス、および失敗アラートの概要を返します。

![保存されたテンプレート、スケジュール、タイムゾーン、終了日、スケジュールの状態、失敗アラートなど、スケジュールされたSQL クエリを確認する同僚の応答](../../assets/sql-data-prep/schedule-query.png)

クエリスケジュール、繰り返し設定、出力データセット、およびアラートについて詳しくは、[&#x200B; クエリスケジュール &#x200B;](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/query-schedules)を参照してください。

## 次の手順 {#next-steps}

<!-- To use your SQL queries in other Coworker workflows, see the following guides: -->

<!-- - [Execute Query in Coworker](../data-insights/sql-execution.md) to run read-only SQL queries and inspect the results. -->
<!-- - [Create an audience with SQL in Coworker](../audiences/create-audience.md) to define, create, and refresh audiences using data lake datasets. -->

基礎となるData Distiller機能とQuery Service機能について詳しくは、次のガイドを参照してください。

- [Data Distillerの概要](https://experienceleague.adobe.com/ja/docs/experience-platform/query/data-distiller/overview)
- [クエリエディターUI ガイド](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/user-guide)
- [クエリスケジュール](https://experienceleague.adobe.com/en/docs/experience-platform/query/ui/query-schedules)
- [クエリサービス SQL リファレンス](https://experienceleague.adobe.com/en/docs/experience-platform/query/sql/overview)
