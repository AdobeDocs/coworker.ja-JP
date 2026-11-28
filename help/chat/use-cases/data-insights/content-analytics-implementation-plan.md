---
title: Adobe Adobe Content Analyticsの導入を共同作業で計画
description: Adobe CX Enterprise CoworkerのACA実装ガイドで、カスタマイズされたAdobe Content Analytics実装計画を作成する方法について説明します。
feature: AI Tools
role: Admin, User
level: Intermediate
doc-type: Feature Video
duration: 00:04:12
last-substantial-update: 2026-11-20T00:00:00.000Z
jira: KT-23165
autotag-review: '2026-11-20T18:22:53.302Z'
TQID: 'https://experienceleague.adobe.com/qi-9yx9JCMrLNmHdTH8iMsFfvRmGK3k7OVRb-w0gS5U'
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 4c82db341547bf3009009a3fea4a88e294ce6c24
workflow-type: tm+mt
source-wordcount: '370'
ht-degree: 0%
---

# Adobe Content Analytics導入の計画

CX Enterprise CoworkerのACA実装ガイドでは、Content Analyticsを既存のCustomer Journey Analytics（CJA）のデプロイメントに追加する場合でも、スタンドアロン設定から開始する場合でも、カスタマイズされたAdobe Content Analytics実装プランを作成する方法について説明します。

## 学習すること

- Coworkerがガイド付き検出プロセスを使用して、ライセンス、チャネル、SDK、行動データ、ID合成、プライバシー、レポート要件を取得する方法。
- 実装フェーズのシーケンス化、所有者の割り当て、依存関係の特定、クリティカルパスのタイムラインの見積もり方法について解説します。
- 既存のCJA導入とスタンドアロンのContent Analytics導入のプランの違い。
- 進捗状況の追跡、前提条件の修正、実装タスクのCSVおよびJiraへのエクスポート方法。

>[!VIDEO](https://video.tv.adobe.com/v/3508669/?captions=jpn&learn=on&enablevpops)

## 既存のCJA デプロイメントへのContent Analyticsの追加

最初のチュートリアルは、すでにCJAをwebとモバイルで利用している企業から始まります。 Adobe TagsおよびWeb SDKはweb サイトをサポートし、Mobile SDKはアプリをサポートし、CJA接続、データビュー、データストリームは既に存在します。

回答にもとづいて、Coworker氏は、実装を成功させるために必要なあらゆるタスクと、実装チームの管理外の依存関係を考慮したプランを作成します。

## スタンドアロンのContent Analyticsの使用

2つ目のチュートリアルは、既存のCJA デプロイメントがないことから始まります。

Coworkerは、Adobeのアカウントチームで行動データの要件を確認し、web行動データのスキーマとデータセットを作成するための計画を作成します。 ガイド付きウィザードにより、CJA接続とデータビューが作成されます。

## 進捗状況の追跡と計画の書き出し

このビデオでは、手順を完了、再オープン、または延期とマークできる、インタラクティブな1 ページのトラッカーを示しています。 共同作業者は、実装の詳細が変更されたときにプランを更新し、そのファイルを再生成できます。

このガイドは、次のような他の書き出し形式をサポートしています。

- **CSV:** フェーズ、労力、所有者、依存関係、およびステータスを含む実装ステップ。
- **Jira:**&#x200B;優先度やストーリーポイントを含む、エピックとしてのフェーズとストーリーとしてのステップを含む、バックログ対応の構造。

## 重要なポイント

Adobe Adobe Customer Journey Analyticsの「ACA導入ガイド」では、導入要件を段階的かつ実行可能な計画に転換しています。 早い段階でセキュリティ、プライバシー、設定の依存関係を明らかにし、最初の環境に適応することで、Adobe Content Analyticsの導入を調整し、追跡できます。
