# Azure AZ-104 学習ガイド

> [!TIP]
> **CBT 模擬試験シミュレーター（GitHub Pages）**: ブラウザからそのまま本試験モード・タイムアタックモード（5分/10分/15分）・学習モードを体験できます。  
> 👉 **[Azure AZ-104 模擬試験 (CBT) を今すぐ受験する](https://jtakasuryuji.github.io/Azure-AZ-104-Study-Guide-JA/)**

このスタディガイドは、**Microsoft Certified: Azure Administrator Associate（AZ-104）** 試験に合格するための日本語学習ガイドです。最新の公式試験ガイド（2026年4月17日改訂準拠）に沿って、実務運用に直結する 5 分野とサービス名称変更を整理しています。同リポジトリ内の [practice-exam.html](practice-exam.html) で実試験 CBT 風の想定模擬試験を受験できます。

## 目次
1. <a href="#introduction">はじめに (Introduction)</a>
2. <a href="#domain-1-manage-azure-identities-and-governance">分野 1: Azure ID とガバナンスの管理 (20–25%)</a>
3. <a href="#domain-2-implement-and-manage-storage">分野 2: ストレージの実装と管理 (15–20%)</a>
4. <a href="#domain-3-deploy-and-manage-azure-compute-resources">分野 3: Azure コンピューティングのデプロイと管理 (20–25%)</a>
5. <a href="#domain-4-implement-and-manage-virtual-networking">分野 4: 仮想ネットワークの実装と管理 (15–20%)</a>
6. <a href="#domain-5-monitor-and-maintain-azure-resources">分野 5: Azure リソースの監視と保守 (10–15%)</a>
7. <a href="#service-name-changes-tracking">サービス名称変更トラッキング</a>

## Introduction
- **公式試験ガイド**: <a href="https://learn.microsoft.com/ja-jp/credentials/certifications/resources/study-guides/az-104">Study guide for Exam AZ-104 (Microsoft Learn)</a>
- **試験形式**: 100 分 / 40〜60 問 / 合格スコア **700 / 1,000** / 試験中 Microsoft Learn 参照可 / 有効期限 1 年（無料オンライン更新）

## Domain 1: Manage Azure Identities and Governance
- **Microsoft Entra ID**: ユーザー・グループ（動的グループ）、デバイス、セルフサービスパスワードリセット（SSPR）、**RBAC**（組み込みロール：所有者・共同作成者・閲覧者、カスタムロール）。
- **ガバナンス**: **Azure Policy**（Deny / Audit / DeployIfNotExists）、リソースロック、管理グループ、タグ継承、Microsoft Cost Management（予算アラート）。

## Domain 2: Implement and Manage Storage
- **アクセス制御**: **Shared Access Signatures (SAS)**（アカウント SAS / サービス SAS / ユーザー委任 SAS）、Stored Access Policy、Microsoft Entra ID 認証、ネットワークアクセス規則（ファイアウォール / サービスエンドポイント / プライベートエンドポイント）。
- **Azure Blob Storage & Azure Files**: ライフサイクル管理ポリシー、不変ストレージ（WORM）、ソフト削除、オブジェクトレプリケーション、**Azure File Sync**（オンプレミス Windows Server との階層同期）。

## Domain 3: Deploy and Manage Azure Compute Resources
- **IaC**: **ARM テンプレート** と **Bicep** による宣言的デプロイ。
- **Azure VM**: 可用性セット（障害ドメイン / 更新ドメイン）、可用性ゾーン、VM Scale Sets（自動スケーリング）、カスタムスクリプト拡張機能、ディスク暗号化。
- **コンテナ & App Service**: **Azure Container Registry (ACR)**、**Azure Container Instances (ACI)**、**Azure Container Apps**、**Azure Kubernetes Service (AKS)**、**Azure App Service**（デプロイスロット、自動スケール、TLS/カスタムドメイン）。

## Domain 4: Implement and Manage Virtual Networking
- **VNet 設計**: サブネット分割、**VNet ピアリング**（非推移的、Gateway Transit 設定）、ユーザー定義ルート（UDR）。
- **セキュリティ**: **NSG（ネットワークセキュリティグループ）**、**ASG（アプリケーションセキュリティグループ）**、**Azure Bastion**（パブリック IP なしで安全に RDP/SSH）。
- **負荷分散と名前解決**: **Azure Load Balancer**（L4：Basic / Standard）、**Azure Application Gateway**（L7：パスベースルーティング・WAF 統合）、**Azure DNS**（パブリック / プライベート DNS ゾーン）、**Network Watcher**（IP フロー検証・ネクストホップ・接続トラブルシューティング）。

## Domain 5: Monitor and Maintain Azure Resources
- **監視**: **Azure Monitor**（メトリクス・アクティビティログ・診断設定）、**Log Analytics ワークスペース（KQL）**、アラートルール＆アクショングループ、VM Insights。
- **バックアップと復旧**: **Recovery Services コンテナー** / **Backup コンテナー**、**Azure Backup**（VM・Azure Files バックアップ）、**Azure Site Recovery (ASR)**（リージョン間 DR レプリケーション＆フェイルオーバーテスト）。

## Service Name Changes Tracking
| 旧名称 | 現名称（AZ-104 準拠） | 備考 |
| --- | --- | --- |
| Azure Active Directory | **Microsoft Entra ID** | ID・RBAC・条件付きアクセス |
| Azure Security Center | **Microsoft Defender for Cloud** | セキュリティ監視・推奨 |
