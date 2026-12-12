---
description: Google BigQueryをCoworker for teamsに接続し、データセットのテーブルをクエリして、マーケティングキャンペーンのオーディエンスを構築し、アクティブ化する方法を説明します。
title: BigQueryへの接続
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
source-git-commit: 7d6769679218c2f7f8d26aad30df051cbfeb54dc
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 0%
---
# BigQueryへの接続 {#bigquery}

Google BigQuery データセットのテーブルをクエリして、キャンペーンオーディエンスを構築し、アクティブ化します。

>[!PREREQUISITES]
>
>このコネクタを使用するには、まず次のコネクタを用意する必要があります。
>
>* プロジェクト ID
>* サービスアカウントキー
>* 顧客のメール
>* データセット

## つながる方法

1. [Coworker for teamsのホームページ &#x200B;](https://coworker-campaigns.experience.adobe.com/){target="_blank"}で、**Context**&#x200B;をクリックし、**Connectors**&#x200B;を選択します。

   ![&#x200B; チームの同僚は、コンテキストが展開され、コネクタが強調表示されたナビゲーションを残しました](./assets/bigquery-1.png)

1. 「**統合を追加**」をクリックします。

   ![&#x200B; コネクタ画面に統合ボタンを追加](./assets/bigquery-2.png)

   >[!NOTE]
   >
   >最初の統合ではない場合は、「コネクタを追加」というボタンが表示されます。

1. BigQuery行で、**Connect**&#x200B;をクリックします。

   ![接続ボタン付きのBigQuery コネクタタイル &#x200B;](./assets/bigquery-3.png)

1. BigQuery **プロジェクト ID**、**サービスアカウントキー**、**クライアントメール**、および&#x200B;**000**&#x200B;を入力します。 「**データセット**」をクリックします。

   ![](./assets/bigquery-4.png)

接続後、コネクタ リストにBigQueryが表示されます。

**切断するには：**

1. コネクタ画面で、Databricks タイルを見つけて、**管理**&#x200B;をクリックします。

1. 「**切断**」をクリックします（現時点では、個人アクセストークンを再入力する必要はありません）。

1. 「**切断**」をもう一度クリックして確認します。
