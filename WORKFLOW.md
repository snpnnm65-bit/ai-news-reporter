# AI News Reporter 構成とワークフロー図

## 1. 作成した内容

| ファイル | 役割 |
|---|---|
| `CLAUDE.md` | プロジェクトメモリ。配信ポリシー(件数・ジャンル配分・トーン・品質ルール)を定義 |
| `.claude/skills/ai-news-reporter/SKILL.md` | 実行ワークフロー本体(収集 → 評価 → 要約 → Slack投稿)とフォールバック、品質チェックリスト |
| `SCHEDULED_TASK_PROMPT.md` | Cloud Scheduled Task の Prompt 欄に貼り付ける文章 |
| `SETUP.md` | 初心者向けセットアップ手順(Node.js → Claude Code → GitHub → Slack → タスク登録 → 動作テスト) |

### システム概要
- 毎朝 08:00 JST に、過去24時間のAI関連ニュースを収集・要約し、Slack `#ai-news` へ自動配信
- 最大5件(水増しなし)、ビジネス影響度★3以上を優先
- 実行環境: Claude Code Cloud Scheduled Task + Slackコネクタ + 内蔵Web検索

## 2. 全体アーキテクチャ

```mermaid
flowchart LR
    S["⏰ Cloud Scheduled Task<br/>毎日 08:00 JST"] --> P["Prompt<br/>SCHEDULED_TASK_PROMPT.md"]
    P --> R["GitHub リポジトリ<br/>ai-news-reporter"]
    R --> K["SKILL.md を読込<br/>+ CLAUDE.md の方針"]
    K --> C["Claude セッション"]
    C <--> W["🔎 Web検索(内蔵)"]
    C --> SL["💬 Slack コネクタ"]
    SL --> CH["#ai-news"]
```

## 3. 実行ワークフロー(SKILL.md)

```mermaid
flowchart TD
    A([08:00 JST 起動]) --> B["Step 1: 情報収集<br/>過去24時間のニュースをWeb検索"]

    B --> B1["ビジネス活用・LLM・エージェント"]
    B --> B2["研究・論文・新モデル"]
    B --> B3["日本のエンタープライズ市場"]
    B1 --> D{"検索結果は<br/>十分か?"}
    B2 --> D
    B3 --> D

    D -- "ほぼ0件" --> N["「本日は特筆すべきAIニュースは<br/>ありませんでした」と1行投稿"]
    D -- "あり" --> E["Step 2: 選定・評価<br/>影響度を★1〜5で採点<br/>重複話題は統合"]

    E --> F["最大5件に絞込<br/>★3以上を優先<br/>ビジネス2 / 研究1 / 日本1 / 最重要1"]
    F --> G["Step 3: 要約(日本語)<br/>タイトル・影響度・媒体名+URL<br/>3〜4行 + 専門用語の解説"]
    G --> H{"品質チェック<br/>URL有効 / 24時間以内 / 重複なし<br/>自分の言葉 / 日本市場の文脈"}
    H -- "NG" --> G
    H -- "OK" --> I["Step 4: Slack投稿<br/>#ai-news(URLプレビュー有効)"]

    I --> J{"投稿成功?"}
    J -- "成功" --> K(["完了報告<br/>投稿件数と選定理由"])
    J -- "失敗" --> L(["エラーをセッションに残して終了<br/>翌日再試行"])
    N --> K
```

## 4. 選定ルールの早見表

| ジャンル | 目安件数 | 例 |
|---|---|---|
| ビジネス活用・LLM・AIエージェント | 約2件 | 導入事例、新プロダクト、資金調達 |
| 研究・論文・新モデル | 約1件 | 主要AI企業の発表、注目論文 |
| 日本のエンタープライズ市場 | 約1件 | 国内企業の導入、規制、日本語モデル |
| 当日最重要トピック | 約1件 | その日最もインパクトの大きい話題 |

## 5. セットアップの流れ(SETUP.md)

```mermaid
flowchart LR
    P1["1. Node.js"] --> P2["2. Claude Code"] --> P3["3. GitHubアカウント"] --> P4["4. リポジトリ作成<br/>& push"]
    P4 --> P5["5. Slack接続<br/>& チャンネル招待"] --> P6["6. Scheduled Task登録<br/>08:00 / Asia/Tokyo"] --> P7["7. Run now で動作テスト"]
```
