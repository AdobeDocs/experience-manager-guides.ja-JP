---
title: AEM GUIDES - API
description: コンテンツ supply chainをAEM Guides REST APIおよびJava SDKと連携させて、コンテンツの取り込み、翻訳、公開およびアセットの後処理を自動化する方法を説明します
feature: Developer Tools, APIs
role: Developer, Admin, Leader
source-git-commit: 8c50bc1d9bac7fa3ce07a3313458110fb5330727
workflow-type: tm+mt
source-wordcount: '411'
ht-degree: 1%

---

# AEM Guides APIを使用したコンテンツのsupply chainへの接続

AEM Guides APIが、コンテンツライフサイクルの各段階の自動化にどのように役立つのかをご確認ください。 このセッションでは、Swagger UIとAEM Guides Java SDKのAEM Guides REST APIについて説明し、DITA コンテンツの取り込み、翻訳のオーケストレーション、出力の生成、アセット後処理の実行など、エンドツーエンドのデモを説明します。 また、長期にわたって進行中の作業がステータスを報告する方法を説明し、AEM Guides上でカスタム統合、ダッシュボード、パイプラインを構築するための実用的なヒントを紹介します。

## セッションの概要

このセッションでは、AEM Guides APIを使用して、コンテンツの取り込み、翻訳、公開、アセットの後処理を自動化する方法を説明します。

## セッション録画

>[!VIDEO](https://video.tv.adobe.com/v/3509172/java-api-guides-api-rest-api)

## ハイライト

- **日付** - 2026年11月30日
- **期間** - 60分
- **Audience** – お客様、パートナー、およびAdobeの従業員

## 重要ポイント

このセッションでは、次のことをおこないます。

- コンテンツのライフサイクル全体でAEM Guides APIの機能を理解する
- Swagger UI （`<aem-url>/libs/fmdita/clientlibs/api-docs/index.html`）でREST APIを探索して試す方法について説明します
- AEM プロジェクトでREST APIを使用するタイミングとJava SDKを使用するタイミングについて説明します
- コンテンツ取り込みの自動化：トピックやマップの作成やアップロード、XMLの検証、バージョンの作成
- 翻訳のオーケストレーション：言語の選択、翻訳プロジェクトの作成、ステータスの追跡
- 公開の自動化：出力プリセットの作成、出力の生成、生成ステータスの追跡
- ユーティリティ APIを使用して、アセットの後処理をトリガーし、そのステータスを確認します

## 関連リソース

- **[セッション デモで使用されているPostman コレクション](./assets/aem-guides-api-demo-postman.zip)**&#x200B;をダウンロードします。 コンテンツの取り込み、翻訳、公開、アセットの後処理について説明します。サンプルのDITA コンテンツ、Postman環境、設定手順を備えたREADMEも含まれます。
- **AEM Guides API ドキュメント** - [Experience League](https://experienceleague.adobe.com/ja/docs/experience-manager-guides/using/api-reference/introduction)
- [Maven Central](https://central.sonatype.com/artifact/com.adobe.aem/aem-guides-sdk-api/overview)および[Javadoc リファレンス &#x200B;](https://javadoc.io/doc/com.adobe.aem/aem-guides-sdk-api/latest/index.html)の&#x200B;**Java SDK for AEM Guides（オンプレミス）** - `com.adobe.aem:aem-guides-sdk-api`
- [Maven Central](https://central.sonatype.com/artifact/com.adobe.aem/aem-dox-sdk-api/overview)および[Javadoc リファレンス &#x200B;](https://javadoc.io/doc/com.adobe.aem/aem-dox-sdk-api/latest/index.html)の&#x200B;**AEM Guides as a Cloud Service用Java SDK** - `com.adobe.aem:aem-dox-sdk-api`
- **コミュニティフォーラム** - Experience Leagueでのセッション固有のコミュニティインタラクションについては、[AEM Guides フォーラム &#x200B;](https://experienceleaguecommunities.adobe.com/t5/experience-manager-guides/bd-p/xml-documentation-discussions?profile.language=ja)をご覧ください。

## さらに詳しく

ご質問がある場合は、<techcomm@adobe.com>にメールをお送りください
