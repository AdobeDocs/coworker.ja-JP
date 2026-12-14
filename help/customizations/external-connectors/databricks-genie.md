---
title: Databricks Genie One外部コネクタ
description: CX Enterprise CoworkerのDatabricks Genie One外部コネクタを、1人あたりのOAuth サインインとデータアクセスに必要な範囲で設定する方法について説明します。
role: Admin, User
level: Beginner
badgeBeta: label="Beta" type="Informative" tooltip="このコネクタはベータ版です。"
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: CX Enterprise Coworker
hide: true
source-git-commit: 9c24cd8766626644c0f4bdd55935bef29f838878
workflow-type: tm+mt
source-wordcount: '1105'
ht-degree: 2%
---

# Databricks Genie One外部コネクタ {#databricks-genie}

[!DNL Databricks Genie One]外部コネクタを使用して、Adobe CX Enterprise Coworkerの平易な言葉で[!DNL Databricks] データについて質問します。 [!DNL Genie One]はSQLを書き込み、チャットで回答を返します。 コネクターは、Coworkerを[!DNL Databricks] ワークスペースの[!DNL Genie One] Model Context Protocol （MCP） サーバーにリンクします。

>[!AVAILABILITY]
>
>[!DNL Databricks Genie One]外部コネクタはベータ版です。 ドキュメントと機能は変更される場合があります。

## コネクタ設定 {#connector-configuration}

コネクタ設定プロセスには、次の2つの別々の部分があります。

* **組織の設定：**&#x200B;管理者はCoworkerを[!DNL Databricks] ワークスペースに接続し、OAuth アプリ接続を設定します。
* **メンバーのアクセス：**&#x200B;各メンバーが自分の[!DNL Databricks] IDでログインします。 アクセスは、そのユーザーの権限に従います。

各人が自分のアカウントでログインします。 コネクタは、OAuth ユーザー間（U2M）認証を使用します。 組織サービス プリンシパルのサインインはサポートされていません。

共同作業者は、追加の[!DNL Databricks]権限を付与しません。 [!DNL Databricks]は、サインイン済みユーザーのIDを使用して、すべてのリクエストに[!DNL Unity Catalog]権限を適用します。

## 前提条件 {#prerequisites}

このコネクタは[!DNL Databricks Genie One]で動作します。 従来の[!DNL Genie] スペース MCP URLはサポートされていません。 [!DNL Databricks SQL] サーバーなどの別の[!DNL Databricks] MCP サーバーを接続するには、統合として個別に追加します。

始める前に、次の項目を確認してください。

* **組織のセットアップ用：** Coworkerで組織コネクタを管理する権限を持つアカウント。
* **[!DNL Databricks] ワークスペースの場合：** [!DNL Genie One]が使用可能なワークスペースのホスト名。 カスタムまたはレガシーの地域URLを介して接続する場合は、ワークスペース IDも必要です。
* **個人ログインの場合：** [!DNL Databricks] OAuth アプリ接続とそのクライアント ID。 また、Coworker リダイレクト URLを登録できる[!DNL Databricks]管理者が必要です。
* **OAuth スコープの場合：** [!DNL Genie One] アクセスの`ai-gateway` スコープと更新トークンの`offline_access` スコープ。
* **[!DNL Databricks] アクセスの場合：** Workspace、[!DNL Genie]、および各メンバーのデータ権限。 共同作業者はこれらの権限を付与しません。

>[!IMPORTANT]
>
>スクリーンショット、チャット、サポートチケットでクライアントの秘密鍵、アクセストークン、その他の資格情報を絶対に共有しない。

手順については、次の[!DNL Databricks] ドキュメントを参照してください。

* [Genie One MCP](https://docs.databricks.com/aws/en/agents/mcp-tools/genie-mcp){target="_blank"}
* [パートナーOAuth アプリケーションを有効または無効にする](https://docs.databricks.com/aws/en/integrations/enable-disable-oauth){target="_blank"}
* [OAuthによるDatabricksへのユーザーアクセスの許可](https://docs.databricks.com/aws/en/dev-tools/auth/oauth-u2m){target="_blank"}

## 組織のコネクタの設定 {#configure-organization}

管理者は、組織内のすべてのユーザーが[!DNL Databricks Genie One] コネクタを利用できるようにします。 組織ページの変更は、組織内のすべてのユーザーに適用されます。 この接続を追加できるのは、組織管理者のみです。 メンバーは、**[!UICONTROL ユーザー]** ビューから設定できません。

1. **[!UICONTROL カスタマイズ]**&#x200B;を開き、**[!UICONTROL 組織]**&#x200B;を選択してから、**[!UICONTROL 外部コネクタ]**&#x200B;を選択します。 **[!UICONTROL Databricks Genie One]** カードで、**[!UICONTROL Configure]**&#x200B;を選択します。

1. **[!UICONTROL Configure Databricks Genie One]** ダイアログで、**[!UICONTROL 接続設定]**&#x200B;を完了します。

   | 設定 | 説明 |
   | --- | --- |
   | **[!UICONTROL Workspace ホスト名]** | 必須。 ワークスペースのホスト名（`<workspace>.cloud.databricks.com`、`<workspace>.gcp.databricks.com`、`<workspace>.azuredatabricks.net`など）。 |
   | **[!UICONTROL Workspace ID]** | ワークスペースごとのURLの場合はオプションです。 [!DNL Databricks]のカスタム URLまたはレガシー地域URLを介して接続する場合は必須です。 |

   共同作業者は、ワークスペース設定から&#x200B;**[!UICONTROL サーバーURL]**&#x200B;を自動的に入力します。 従来の[!DNL Genie] スペース MCP URLを入力しないでください。

1. **[!UICONTROL 認証]**&#x200B;で、ワークスペース OAuth アプリケーションの資格情報を入力します。 各メンバーは、独自の[!DNL Databricks] IDでアプリを認証します。

   | 設定 | 説明 |
   | --- | --- |
   | **[!UICONTROL クライアント ID]** | 必須。 アプリ接続の作成後に[!DNL Databricks]が表示するクライアント ID。 共同作業者は、各人を[!DNL Databricks]のサインインページに送信するために使用します。 |
   | **[!UICONTROL クライアント秘密鍵]** | オプション。 秘密鍵を入力できるのは、アプリ接続を機密クライアントとして作成した場合のみです。 クライアントシークレットがない場合、アプリはパブリッククライアント設定を使用します。 |

   コネクタは、[!DNL Genie One] アクセス用の`ai-gateway` スコープと更新トークン用の`offline_access`を要求しています。 `genie` スコープのトークンは、[!DNL Genie One]からHTTP 403を返します。 `ai-gateway`の代わりに`genie`を使用しないでください。

   登録手順については、**[!UICONTROL Workspace OAuth アプリ設定]**&#x200B;を選択してください。 OAuth アプリの組織の承認プロセスとアクセス要求に従います。

   ![自動生成されたサーバーURL、ワークスペースのホスト名およびワークスペース ID フィールド、個人ごとのOAuth クライアント資格情報、MCP プロトコル、および300秒の読み取りタイムアウトを含むDatabricks Genie One ダイアログを設定します。](./assets/databricks-genie/databricks-genie-one-org.png){width="594" zoomable="yes"}

1. **[!UICONTROL 接続の詳細]**&#x200B;を確認し、**[!UICONTROL 接続を保存]**&#x200B;を選択します。 プロトコルはMCPで、読み取りタイムアウトは300秒です。

1. 保存した接続設定を開いてログインし、そのツールをテストします。

コネクタには、次のツールが用意されています。

| ツール | 説明 |
| --- | --- |
| `genie_ask` | [!DNL Genie]さんに質問します。 |
| `genie_poll_response` | まだ処理中の応答のステータスを確認します。 |
| `genie_get_query_result` | クエリ結果を取得します。 |
| `genie_cancel_response` | 応答をキャンセルします。 |

テストが成功しても、各メンバーが必要な[!DNL Databricks]権限を持っていることを確認できません。

## コネクタをメンバーとして使用 {#use-as-member}

管理者がコネクタを設定したら、独自の&#x200B;**[!UICONTROL カスタマイズ]** ビューからコネクタを開きます。 メンバーは接続を表示およびテストできますが、変更または削除することはできません。

1. **[!UICONTROL カスタマイズ]**&#x200B;を開き、**[!UICONTROL ユーザー]**&#x200B;を選択してから、**[!UICONTROL 外部コネクタ]**&#x200B;を選択します。

1. **[!UICONTROL Databricks Genie One]** カードを検索します。 組織がコネクタを設定していない場合、カードに「**[!UICONTROL 未設定]**」と「**[!UICONTROL まだ利用できません」と表示されます。 管理者がこの設定を行う必要があります。]** メンバーに&#x200B;**[!UICONTROL Configure]** ボタンはないので、管理者に[&#x200B; コネクタの設定](#configure-organization)を依頼してください。

1. カードに「**[!UICONTROL ログインが必要]**」と表示されたら、コネクタを開いてログインを開始し、目的のアカウントで[!DNL Databricks]にログインします。 必要なシングルサインオン（SSO）または多要素認証（MFA）の手順を完了します。

1. Coworkerに戻ったら、コネクタに&#x200B;**[!UICONTROL Connected]**&#x200B;が表示されていることを確認します。 管理者が有効にしたツールを確認し、必要に応じて&#x200B;**[!UICONTROL 接続をテスト]**&#x200B;を選択します。

   テストが成功すると、**[!UICONTROL 接続が成功]**&#x200B;し、使用可能なツールの数が表示されます。

メンバービューは読み取り専用です。 管理者が有効にした接続ステータスとツールが表示されます。 組織のOAuth クライアントシークレットを入力したり、ツールの選択を変更したりすることはありません。 接続が失敗した場合、コネクタの詳細にエラーと技術的な詳細が表示されます。 技術情報をコピーして、管理者と共有します。

接続ステータスでは、特定のデータへのアクセスは保証されません。 [!DNL Databricks] ワークスペース、[!DNL Genie]およびデータ権限は引き続き適用されます。

## アクセスのトラブルシューティング {#troubleshoot-access}

設定、ログイン、またはアクセスに失敗した場合は、管理者に次の点を確認してください。

| 問題 | 確認すべきこと |
| --- | --- |
| サーバーのURLが解決しない | 正しいワークスペースホスト名を入力します。 カスタム URLまたはレガシーの地域URLを使用する場合は、ワークスペース IDを含めます。 Coworkerは、これらの設定からサーバーURLを生成します。 |
| OAuth ログインが失敗するか、リダイレクト URLが一致しません | [!DNL Databricks] OAuth アプリ接続に、目的のCoworker環境に対してリダイレクト URLが登録されています。 クライアント IDと、使用する場合はクライアントの秘密鍵が正しい。 |
| [!DNL Genie One]がHTTP 403を返します | OAuth トークンのスコープは`genie`ではなく`ai-gateway`です。 コネクタは、更新トークンの`offline_access`も要求しています。 |
| サインインは成功しましたが、[!DNL Genie]要求が失敗しました | サインインしたメンバーには、必要なワークスペース、[!DNL Genie]およびデータ権限があります。 管理者は、技術的な詳細と有効なツールを確認できます。 |
| メンバーはコネクタを表示または設定できません | 管理者は、最初に&#x200B;**[!UICONTROL 組織]** ビューで[!DNL Databricks Genie One]を設定する必要があります。 メンバーはこの接続を作成できません。 |
