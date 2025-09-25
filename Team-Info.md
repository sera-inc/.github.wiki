# 👥 チーム情報

## 🌟 プロジェクトチーム

### プロジェクトマネージャー
- **名前**: [PM名]
- **Slack**: @pm-name
- **Email**: pm@sera-inc.co.jp
- **GitHub**: [@pm-github]
- **責任範囲**: 
  - プロジェクト全体の進行管理
  - ステークホルダーとの調整
  - リスク管理・課題解決

### テクニカルリード
- **名前**: [TL名]
- **Slack**: @tl-name
- **Email**: tl@sera-inc.co.jp
- **GitHub**: [@tl-github]
- **責任範囲**:
  - 技術仕様の策定
  - アーキテクチャ設計
  - コードレビュー・技術指導

### フロントエンド開発
- **名前**: [FE名]
- **Slack**: @fe-name
- **Email**: fe@sera-inc.co.jp
- **GitHub**: [@fe-github]
- **担当技術**: React, TypeScript, CSS
- **責任範囲**: UI/UX実装、フロントエンド最適化

### バックエンド開発
- **名前**: [BE名]
- **Slack**: @be-name
- **Email**: be@sera-inc.co.jp
- **GitHub**: [@be-github]
- **担当技術**: Python, FastAPI, PostgreSQL
- **責任範囲**: API開発、データベース設計、サーバー構築

### QAエンジニア
- **名前**: [QA名]
- **Slack**: @qa-name
- **Email**: qa@sera-inc.co.jp
- **GitHub**: [@qa-github]
- **責任範囲**: テスト設計・実行、品質保証、自動化

## 📞 連絡先・緊急時対応

### 業務時間内 (平日 9:00-18:00)
1. **Slack**: #project-team チャンネル
2. **Email**: 個別連絡
3. **Zoom**: 定例会議・臨時会議

### 緊急時 (業務時間外・休日)
1. **PM携帯**: [電話番号]
2. **TL携帯**: [電話番号]
3. **緊急Slack**: #emergency-support

## 📅 会議スケジュール

### 定例会議

#### 週次進捗会議
- **頻度**: 毎週月曜日 10:00-11:00
- **参加者**: 全チームメンバー
- **議題**: 
  - 前週の振り返り
  - 今週の計画
  - 課題・リスクの共有
- **Zoom**: [会議リンク]

#### デイリースタンドアップ
- **頻度**: 平日毎日 9:30-9:45
- **参加者**: 開発メンバー
- **議題**:
  - 昨日の成果
  - 今日の予定
  - ブロッカー・課題
- **Slack**: #daily-standup チャンネル

#### 月次レビュー会議
- **頻度**: 月末最終金曜日 15:00-16:00
- **参加者**: ステークホルダー含む
- **議題**:
  - 月次成果報告
  - KPI進捗確認
  - 次月計画
- **Zoom**: [会議リンク]

### 技術会議

#### アーキテクチャレビュー
- **頻度**: 隔週水曜日 14:00-15:00
- **参加者**: テクニカルリード、シニア開発者
- **議題**: 技術選定、設計レビュー

#### コードレビュー会議
- **頻度**: 週次金曜日 16:00-17:00
- **参加者**: 開発チーム全員
- **議題**: コード品質、ベストプラクティス共有

## 🛠️ 開発体制・ワークフロー

### Git ワークフロー
```mermaid
gitGraph
    commit id: "main"
    branch develop
    checkout develop
    commit id: "feature準備"
    branch feature/new-function
    checkout feature/new-function
    commit id: "機能開発"
    commit id: "テスト"
    checkout develop
    merge feature/new-function
    commit id: "統合テスト"
    checkout main
    merge develop
    commit id: "リリース"
```

### 作業手順
1. **Issue作成**: GitHub Issuesで作業を管理
2. **ブランチ作成**: `feature/issue-number-description`
3. **開発・テスト**: ローカル環境での実装
4. **Pull Request**: コードレビュー依頼
5. **レビュー**: チームメンバーによる確認
6. **マージ**: developブランチに統合
7. **リリース**: mainブランチへのマージ・デプロイ

### ツール・プラットフォーム

| カテゴリ | ツール | 用途 |
|----------|--------|------|
| **コミュニケーション** | Slack | 日常的な連絡・相談 |
| **ビデオ会議** | Zoom / Google Meet | 会議・ペアプログラミング |
| **プロジェクト管理** | GitHub Projects | タスク・進捗管理 |
| **ドキュメント** | GitHub Wiki | 仕様書・手順書 |
| **コードリポジトリ** | GitHub | ソースコード・バージョン管理 |
| **CI/CD** | GitHub Actions | 自動テスト・デプロイ |
| **監視** | DataDog | アプリケーション・インフラ監視 |
| **ログ管理** | CloudWatch | システムログ・エラー追跡 |

## 📚 オンボーディング（新メンバー向け）

### 初日
- [ ] Slackチャンネルへの招待
- [ ] GitHubリポジトリアクセス権限付与
- [ ] 開発環境セットアップ
- [ ] チームメンバー紹介

### 1週目
- [ ] プロジェクト概要説明
- [ ] 技術スタック・アーキテクチャ理解
- [ ] 開発ワークフロー体験
- [ ] 初回コードレビュー

### 1ヶ月目
- [ ] メインタスクの割り当て
- [ ] 独立した機能開発
- [ ] チーム内での技術共有

### 参考資料
- [[Development Guide]] - 開発環境・コーディング規約
- [[Architecture]] - システム構成・技術仕様
- [[Project Plan]] - プロジェクト全体計画

---

*最終更新: $(date '+%Y-%m-%d %H:%M:%S JST')*
