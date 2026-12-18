---
title: Coworkerでのクレジットの管理
description: クレジットの使用状況を表示する方法、ユーザーの月単位クレジット制限を設定する方法、Adobe CX Enterprise Coworkerのアラートを理解する方法について説明します。 自社の消費量を監視し、支出を管理。
last-substantial-update: 2026-12-18
level: Beginner
role: Admin
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 581cd6ce-99bf-5c0a-91a6-4c785bc9bf93
    internal-label: Admin settings
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 477028ca0c75dc784c285cbf48ac4e327ed1006d
workflow-type: tm+mt
source-wordcount: '1436'
ht-degree: 1%
---
<!--
DRAFT. Sources: product demo transcript and the Monetization PRD (December release).
Remove this comment and all FLAG and TODO comments before commit.

OUT OF SCOPE FOR THIS PAGE (internal, later phases, or hidden at the December release):
rate card and tiers, credits by action, flat 25 credits per prompt, limits for user groups,
agent limits and human-vs-agent split, request-more-credits flow, audit of limit changes,
org-level alerts, runaway-prompt cap, per-user own-usage view. Do not add them until they ship.
-->
# 同僚でのクレジットの管理 {#manage-credits}

Adobe CX Enterprise Coworkerのクレジット管理では、自社と各ユーザーが費やしたクレジット数を確認し、ユーザーに対して毎月のクレジット制限を設定できます。 クレジット制限は、Coworkerの使用状況をライセンス内に保つのに役立ちます。

>[!NOTE]
>
>信用管理は徐々に普及しています。 **[!UICONTROL 管理者設定]**&#x200B;に&#x200B;**[!UICONTROL クレジット]**&#x200B;が表示されない場合、組織にはまだクレジットがありません。

<!-- FLAG: PRD says the Credits page is shown only to allowlisted orgs (feature flag). Confirm the customer-facing wording of this note. -->

## 始める前に {#before-you-begin}

クレジットの使用状況を表示したり、クレジット制限を設定したりするには、共同作業者の管理者である必要があります。 クレジット管理を利用するのにAdobe Experience Platformライセンスは必要ありません。

* 組織には、クレジットを含むCoworker ライセンスが必要です。
* 組織の&#x200B;**[!UICONTROL システム管理者]**、または[!DNL Adobe Admin Console]の[!DNL Adobe Experience Platform]件中&#x200B;**[!UICONTROL 製品管理者]**&#x200B;である必要があります。 詳しくは、[同僚のアクセス制御](./access-control.md#add-coworker-admins)を参照してください。

管理者ではないユーザーには&#x200B;**[!UICONTROL 管理者設定]**&#x200B;が表示されません。

## クレジット管理の仕組み {#how-credits-work}

各組織には、年間ライセンス期間の合計ライセンスクレジット数があります。 従業員がクレジットを使用する場合： クレジット管理では、管理者は次の制御を行うことができます。

* **表示：**&#x200B;組織のライセンス済み、使用済み、利用可能なクレジット、使用状況、および各ユーザーの使用状況を表示します。
* **制限：**&#x200B;各ユーザーに対して月単位のクレジット制限を設定します。
* **アラート：** ユーザーと管理者は、使用制限に近づくと通知を受け取ります。
* **履行：** ユーザーが制限に達すると、制限がリセットされるか上限を上げるまで、Coworkerはそのユーザーからの新しいプロンプトをブロックします。

デフォルトでは、制限はオフになっています。 制限を設定するまで、ユーザーに対して何も変更されません。 クレジット制限は個々のユーザーに適用されます。 ユーザーグループの制限はまだ利用できません。

## クレジット管理を開く {#open-credit-management}

1. 「同僚」エクスペリエンスを開きます。 手順については、「[同僚にログイン &#x200B;](/help/chat/ui-guide.md#sign-in)」を参照してください。
1. プロファイルメニューを開き、**[!UICONTROL 管理者設定]**&#x200B;をクリックします。
1. 「**[!UICONTROL クレジット]**」をクリックします。

   **[!UICONTROL クレジット]** ページが開き、**[!UICONTROL 概要]**&#x200B;と&#x200B;**[!UICONTROL 割り当て]**&#x200B;の2つのタブが表示されます。

   <!-- TODO: Add screenshot of Admin settings with the Credits card highlighted. -->

## クレジット使用状況の表示 {#view-credit-usage}

使用状況ビューを使用して、組織および各ユーザーの使用状況を監視します。 使用状況データは2時間以内に更新されるため、最近のアクティビティがまだ表示されない場合があります。

1. [&#x200B; クレジット管理を開く](#open-credit-management)。

   ![選択した期間に使用されたクレジット、選択した期間の使用状況、使用状況グラフを表示するクレジット ページ。](./assets/credits-overview.png)

1. [!UICONTROL &#x200B; クレジット &#x200B;] ページで、**[!UICONTROL 概要]**&#x200B;をクリックします。
1. Selectは、最初のドロップダウンメニューの期間タイプ（例：**[!UICONTROL 月]**）です。
1. 矢印または2番目のドロップダウンメニューを使用してピリオドをSelectします。

   日付はすべてUTCです。 このページには、データが実行される日付が表示されます。

1. 使用されている&#x200B;**[!UICONTROL クレジット]**&#x200B;とその横または下に表示されている日付範囲を確認します。選択した期間の使用状況が表示されます。 例えば、**[!UICONTROL クレジットが使用されています・ 12月1日 – 12月18]**。

   * 進捗状況バーには、年間合計ライセンスクレジットのうち使用されたクレジットと残りのクレジットが表示されます。
   * ステータスインジケーターは、制限の範囲内にあるかどうかを示します（例：**[!UICONTROL 制限の範囲内]**）。
   * データソース （**[!UICONTROL ライセンス使用状況]**）と最終更新日時がプログレスバーの下に表示されます。

1. 選択した期間の概要カードを確認します。

   * **[!UICONTROL か月]**&#x200B;のビューでは、2番目のカードは&#x200B;**[!UICONTROL 月分割]**&#x200B;です。 年間ライセンスクレジットから得られた月額の提案された金額が表示されます。 この金額は提案であり、制限ではありません。
   * **[!UICONTROL 使用済み]**&#x200B;には、選択した期間に使用されたクレジットが表示され、前期間と比較されます。 **[!UICONTROL 年]** ビューでは、このカードには日別平均利用状況も表示されます。
   * **[!UICONTROL か月]**&#x200B;のビューでは、**[!UICONTROL 今月の残り]**&#x200B;は、選択した月に残っているクレジットを表示します。

   クレジットは毎年ライセンスされています。 **[!UICONTROL 月]**&#x200B;および&#x200B;**[!UICONTROL 四半期]**&#x200B;のビューでは、バナーは、月間金額が均等に分割され、制限ではなく提案に過ぎないと説明しています。 バナーを使用して、選択した期間の残りの金額を解釈します。クレジット制限を表すものではありません。

   使用済みクレジットは、ライセンス開始日の記念日にリセットされます。 未使用のクレジットは引き継ぎません。

1. 利用状況チャートを確認しましょう。

   * **[!UICONTROL 累積使用状況]**&#x200B;は、選択した期間に使用されたクレジットの実行合計を示します。
   * **[!UICONTROL 1日の利用状況]**&#x200B;には、選択した期間に毎日利用されたクレジットが表示されます。 点線は、1日の平均を示します。
   * **[!UICONTROL 月間合計]**&#x200B;には、年間ライセンス期間の各月に使用されたクレジットが表示されます。 Selectは1か月で見る。 ライセンス期間の一部が最初の月に開始された場合、最初の月は月の一部のみをカバーできます。

   <!-- FLAG: Confirm the other period types in the first dropdown menu and whether "Used" compares to the same days of the previous month. -->

1. 「**[!UICONTROL 割り当て]**」をクリックします。
1. ユーザーのテーブルを確認します。

   このページには、使用状況がリセットされた日付と、制限が最後に更新された日時が表示されます。 テーブルには次の列があります。

   * **[!UICONTROL ユーザー]**&#x200B;には、各ユーザーの名前と電子メールアドレスが表示されます。 列の見出しをクリックして、表を並べ替えます。
   * 今月&#x200B;**[!UICONTROL クレジット]**&#x200B;には、ユーザーが今月使用したクレジットが表示されます。
   * **[!UICONTROL 月間制限]**&#x200B;はユーザーの制限を示します。ユーザーが免除されている場合は&#x200B;**[!UICONTROL 制限なし]**。
   * 制限&#x200B;**の**%は、ユーザーが使用した制限の割合を示し、進行状況バーが表示されます。
   * **[!UICONTROL ステータス]**&#x200B;は、ユーザーが&#x200B;**[!UICONTROL アクティブ]**、**[!UICONTROL 非アクティブ]**、または上限（**[!UICONTROL 上限]**）に達したかどうかを示します。

   テーブルの上のカウンターは、ユーザー数を示します。例えば、126人中50人です。 ユーザーを検索するには、**[!UICONTROL 検索]**&#x200B;に名前または電子メールアドレスを入力します。

   <!-- FLAG: Confirm whether the table can be filtered or exported as a CSV file (PRD V1), and whether the 50 of 126 counter means paging or a loaded subset. Groups aren't in the December release. -->

   <!-- TODO: Add screenshot of the usage view with data. A production-like environment is needed. -->

制限設定に移動するには、「**[!UICONTROL 概要]**」タブの「**[!UICONTROL 制限を管理]**」をクリックします。

<!-- FLAG: Confirm where Manage limits leads. -->

>[!NOTE]
>
>Coworkerに表示されるクレジットは、Coworker クレジットのみをカウントします。 [!DNL Adobe Experience Platform] ライセンス使用時のAI クレジットの合計には、[!DNL Adobe Experience Manager]などの他のエージェントからのクレジットも含まれます。 この2つの数字は、その理由で異なります。

## 月次クレジット制限の設定 {#set-credit-limits}

毎月のクレジット制限を設定し、各ユーザーが支払えるクレジット数を制御できます。 1人のユーザー、選択したユーザー、またはすべてのユーザーに対して制限を設定できます。 年間ライセンス期間に関係なく、各暦月（UTC）の開始時にリセットされる制限。 「**[!UICONTROL 割り当て]**」タブには、次のリセットの日付が表示されます。

1. [&#x200B; クレジット管理を開く](#open-credit-management)。
1. 「**[!UICONTROL 割り当て]**」をクリックします。

   ![割り当てタブには、月間制限と「すべてのユーザーの制限を設定」ボタンを含むユーザーのテーブルが表示されます。](./assets/credits-allocation.png)

   この表には、Coworkerにアクセスできるユーザーとテクニカル（サービス）アカウントが一覧表示されます。 Coworkerからブロックされているユーザーは、資格がなく、クレジットを受け取りません。

   <!-- FLAG: PRD says technical accounts are IMS users, are eligible, and get no special experience in Phase 1. -->

1. 制限を設定するSelectのユーザー。

   * 1人のユーザーを選択するには、そのユーザーの行にある編集アイコンをクリックします。
   * 複数のユーザーを選択するには、各ユーザーの横にあるチェックボックスを選択し、**[!UICONTROL 制限を設定]**&#x200B;をクリックします。 ユーザーを検索するには、**[!UICONTROL 検索]**&#x200B;に名前または電子メールアドレスを入力します。
   * すべてのユーザーを選択するには、**[!UICONTROL すべてのユーザーの制限を設定]**&#x200B;をクリックします。

   <!-- FLAG: The screenshot shows the row edit icon, the row checkboxes, and Set limit for all users, but not the dialog that opens or a Set limit button after you select rows. Confirm the labels and flow for each entry point. -->

1. 次のいずれかのオプションを選択します。

   * **[!UICONTROL カスタム制限]:**&#x200B;選択したユーザーが毎月使用できるクレジット数を入力します。 例えば、「100」と入力すると、選択した50人のユーザーを1か月あたり100 クレジットに制限できます。 0を入力すると、ユーザーはCoworkerを開きますが、送信プロンプトの送信をブロックできます。
   * **[!UICONTROL 制限なし]:**&#x200B;選択したユーザーを制限から除外します。 使用状況は引き続き追跡されます。 このオプションは、経営陣や管理者など、Coworkerの機能を検討する必要があるユーザーに使用します。

   <!-- FLAG: The demo noted this interface is still being revised. Confirm the button and option labels. PRD describes a default rule for all users with an option "Overwrite existing custom limits" (custom limits are kept unless selected), and a 1x to 10x multiplier. Confirm whether these appear in the December UI. -->

1. 選択範囲の概要を確認します。
1. 「**[!UICONTROL 適用]**」をクリックします。

   ユーザーリストに、選択した各ユーザーの月間制限が表示されるようになりました。

   <!-- TODO: Add screenshot of the limit options and review summary. -->

## アラートと制限について {#alerts-and-enforcement}

Coworkerは、使用が月間制限に近づくとユーザーと管理者に通知し、ユーザーが月間制限に達すると制限を適用します。 アラートは、制限を設定した後にのみ開始されます。

| 用途 | 利用者に表示される情報 | 管理者が受け取る内容 |
| --- | --- | --- |
| 上限の80%または90% | プロンプトバーの上に警告と通知を表示します（毎月、しきい値ごとに1回）。 | 組織内の最初のユーザーが80%に達すると、管理者は1つの即時通知を受け取ります。 その後、ユーザーは週次サマリーに表示されます。 |
| 上限の100% | 新しいプロンプトはブロックされます。 プロンプトバーは無効になっており、誰に連絡すべきかを示すメッセージが表示されます。 | 週別サマリーには、制限に達したユーザーが含まれます。 |

次の点に注意してください。

* 既に開始したプロンプトは、ユーザーが上限を超えても常に完了します。 チームメンバーは、各プロンプトが開始される前に制限を確認します。
* ブロックは、ユーザーが制限を超えてから最大20分後に有効になります。
* 毎週の要約は、月曜日の09:00 UTCに送信されます。 制限の80%以上のユーザー数と、個人名のない100%のユーザー数を示します。 日や時間は変えられません。
* 通知は、通知設定で選択した各人物が選択したチャネルに送信されます。 ユーザーと管理者には専用のメールが届きません。
* 例えば、組織全体のライセンス済みクレジットの80%に達した場合など、組織レベルでのアラートはまだ利用できません。

<!-- FLAG: PRD A4 and E1. Confirm the blocked-user message text (PRD: under review), and that the Monday 09:00 UTC default is customer-facing. -->

ユーザーがブロックされると、組織の管理者の名前とメールアドレスを一覧表示するダイアログを開くことができます。 ユーザーを続行するには、月間制限を[上げるか削除します](#set-credit-limits)。

<!-- FLAG: Confirm that raising or removing the limit takes effect immediately (PRD notes up to 20 minutes of lead time for enforcement). -->

## このトピックに関するその他のヘルプ {#more-help}

* [同僚のアクセス制御](./access-control.md)
* [Audit Coworker イベント](./audit.md)
