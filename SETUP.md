# AI News Reporter セットアップ手順(初心者向け詳細版)

毎朝8時(JST)にAIニュースをSlackへ自動配信するシステムを構築する手順です。  
**各ステップ、コマンド1行ごとに区切って説明しています。** 順番に進めれば完成します。

---

## 所要時間
- 全体で **30分〜1時間** ほど
- 途中で詰まってもOK。各ステップにトラブルシュート欄あり

---

## パート1: Node.js のインストール

「Node.js」は Claude Code を動かすために必要なソフトウェアです。

### 1-1. 既にインストールされているか確認

1. Macの「**ターミナル**」アプリを開く
   - 見つけ方: `Command + Space` → 「ターミナル」と入力 → Enter
2. 以下のコマンドをコピペして Enter:

   ```
   node -v
   ```

3. 結果を確認:
   - `v20.10.0` のような数字が出たら → **既にインストール済み。パート2へ進む**
   - `command not found: node` と出たら → 次の 1-2 へ進む

### 1-2. Node.js をインストール(未インストールの場合)

**一番簡単な方法: 公式インストーラー**

1. ブラウザで https://nodejs.org/ja を開く
2. 「**LTS**(推奨版)」と書かれた大きなボタンをクリックしてダウンロード
3. ダウンロードした `.pkg` ファイルをダブルクリック
4. 案内に従ってクリックしていく(全て「続ける」「同意する」でOK)
5. インストール完了後、ターミナルを**一度閉じて開き直す**
6. もう一度 `node -v` を実行してバージョンが表示されればOK

---

## パート2: Claude Code のインストール

1. ターミナルで以下を実行:

   ```
   npm install -g @anthropic-ai/claude-code
   ```

2. インストールが完了したら(数十秒〜1分ほど)、以下を実行:

   ```
   claude
   ```

3. ブラウザが自動で開き、Claudeログイン画面が表示される
4. 普段 Claude で使っているアカウントでログイン
5. 「Authorize」(承認)をクリック
6. ターミナルに戻って、Claude Codeのプロンプトが表示されればOK
7. 一旦終了するには `Ctrl + C` を2回押す(またはターミナルを閉じる)

**トラブル**: `Permission denied` エラーが出たら、代わりに以下を実行:
```
sudo npm install -g @anthropic-ai/claude-code
```
(Macのパスワードを求められるので入力)

---

## パート3: GitHub アカウントの準備

Cloud Scheduled Task は GitHub リポジトリを最低1つ必要とします。

### 3-1. GitHub アカウントを作成(既に持っている場合はスキップ)

1. https://github.com/signup にアクセス
2. メールアドレス・パスワード・ユーザー名を入力して登録
3. 登録完了

### 3-2. Git を Mac で使える状態にする

1. ターミナルで以下を実行:

   ```
   git --version
   ```

2. バージョン番号が出たらOK。出ない場合は以下が出るはず:
   ```
   xcode-select: note: no developer tools were found...
   ```
   → この場合、`Command Line Tools`のインストール画面が自動で出てくるので、インストールボタンを押す(完了まで数分)

3. Gitに自分の情報を教える(初回のみ):

   ```
   git config --global user.name "あなたの名前"
   ```
   
   ```
   git config --global user.email "your-email@example.com"
   ```
   ※ 名前とメールアドレスはGitHubに登録したものを使う

---

## パート4: GitHub にリポジトリを作成

### 4-1. GitHub 上で空のリポジトリを作る

1. ブラウザで https://github.com/new を開く
2. 以下を入力:
   - **Repository name**: `ai-news-reporter`
   - **Description**: (空欄でOK)
   - **Private**(プライベート)を選択 ← 重要
   - **「Add a README file」のチェックは外す** ← 重要(後で自分でアップロードするため)
3. 画面下の「**Create repository**」をクリック
4. 次の画面に表示されるURL(例: `https://github.com/yourname/ai-news-reporter.git`)を**メモしておく**

### 4-2. ダウンロードしたフォルダを配置

1. 私から渡された `ai-news-reporter` フォルダを、分かりやすい場所(例: デスクトップ)に置く
2. ターミナルで、そのフォルダに移動:

   ```
   cd ~/Desktop/ai-news-reporter
   ```
   ※ デスクトップに置いていない場合は、場所を調整してください

3. 今いる場所を確認(念のため):

   ```
   ls
   ```
   
   `CLAUDE.md` `SETUP.md` `SCHEDULED_TASK_PROMPT.md` `.claude` などが表示されればOK

### 4-3. ファイルを GitHub にアップロード

以下のコマンドを**1行ずつ**順番に実行してください。

1. Git の管理下に入れる:
   ```
   git init
   ```

2. すべてのファイルを対象に追加:
   ```
   git add .
   ```

3. コミット(記録)を作る:
   ```
   git commit -m "Initial setup for AI News Reporter"
   ```

4. ブランチ名を `main` に:
   ```
   git branch -M main
   ```

5. GitHubのリポジトリと接続(**下のURLはあなたのものに置き換える**):
   ```
   git remote add origin https://github.com/yourname/ai-news-reporter.git
   ```
   ※ `yourname` の部分を、自分のGitHubユーザー名に書き換えて実行

6. アップロード実行:
   ```
   git push -u origin main
   ```

7. 初回は GitHub の認証画面がブラウザで開く → ログインして許可

### 4-4. アップロードされたか確認

1. ブラウザで自分のリポジトリページを開く
2. `CLAUDE.md` や `.claude` フォルダが表示されていればOK

**トラブル**: `Authentication failed` と出たら、GitHubの**Personal Access Token**が必要です。  
→ https://github.com/settings/tokens → 「Generate new token(classic)」→ 権限は `repo` にチェック → 生成されたトークン文字列をパスワード代わりに入力

---

## パート5: Slackコネクタの接続

### 5-1. claude.ai 側でSlackを接続

1. ブラウザで https://claude.ai/settings/connectors を開く
2. Slackコネクタを探す
3. 「**接続**」をクリック
4. Slackの認証画面で、対象のワークスペースを選択
5. 「**許可する**」をクリック

### 5-2. 投稿先チャンネルにClaudeを招待

※ これは既に完了していますね。未完了ならSlackで`/invite @Claude`を実行。

---

## パート6: Cloud Scheduled Task の登録

ここからが本番です。

### 6-1. タスク作成画面を開く

1. ブラウザで https://claude.ai/code/scheduled を開く
2. 右上の「**New scheduled task**」ボタンをクリック

### 6-2. 各項目を入力

画面に沿って順に入力していきます。

#### ① Name(タスク名)
```
Daily AI News to Slack
```
と入力

#### ② Prompt(プロンプト)

`SCHEDULED_TASK_PROMPT.md` の中身を全部コピーして、Promptの入力欄に貼り付け。

具体的には以下の文章です:

```
あなたは AI News Reporter スキルを使って、今日のAIニュースダイジェストを作成し、Slackへ投稿します。

重要: すべての出力は日本語で行ってください。 Slackへの投稿、要約、完了報告、エラー時のメッセージに至るまで、すべて日本語で記述してください。英語記事を情報源にする場合も、必ず日本語に翻訳して投稿します。固有名詞(企業名・製品名)は英語表記のままで構いません。

プロジェクトの .claude/skills/ai-news-reporter/SKILL.md を読み込み、そこに定義されたワークフロー(Step 1〜4)を実行してください。

実行時の具体的な要件:
- 対象期間: 過去24時間以内のニュース
- 件数: 最大5件(該当が少ない日は少なくて良い)
- ジャンル配分: ビジネス活用・研究・日本市場をバランス良く
- 投稿先: Slackチャンネル #ai-news
- ビジネス影響度★3以上を優先
- 元記事の文章を直接コピーせず、必ず自分の言葉で要約する
- 専門用語には簡潔な解説を添える

SKILL.md の「品質チェックリスト」を満たしてからSlackへ投稿してください。

Slackへの投稿が完了したら、何件投稿したかと選定の簡単な理由を報告して終了してください。
```

#### ③ Repositories(リポジトリ)

- 「**Add repository**」ボタンをクリック
- さきほど作った `ai-news-reporter` を選択
- もしリストに出てこない場合 → 「Connect to GitHub」でGitHub認証が必要

#### ④ Environment(実行環境)

- 「**Default**」のままでOK
- (変更しなくて大丈夫)

#### ⑤ Schedule(スケジュール)

- Frequency: 「**Daily**」を選択
- Time: 「**08:00**」に設定
- Timezone: 「**Asia/Tokyo**」を選択(または「JST」で検索)

#### ⑥ Connectors(コネクタ)

- 接続済みのコネクタが自動で一覧表示される
- **Slack以外のチェックは外す**(不要なものを動かさないため)
- Slackだけチェックが入っている状態にする

### 6-3. タスクを作成

画面下の「**Create**」ボタンをクリック。

作成したタスクの詳細ページに自動で遷移します。

---

## パート7: 動作テスト

### 7-1. 即時実行

1. タスク詳細ページの「**Run now**」ボタンをクリック
2. 新しいセッションが始まり、Claudeがニュースを検索し始める
3. 実行には 3〜10分 ほどかかる

### 7-2. 結果を確認

1. Slackの `#ai-news` チャンネルを開く
2. Claudeからの投稿が来ていればOK

### 7-3. もし投稿されなかったら

タスク詳細ページに、実行されたセッションの履歴が表示されます。

1. 最新のセッションをクリック
2. Claudeがどこで止まったか、エラーを出しているかを確認
3. よくある原因:
   - Slackコネクタが接続されていない → パート5をやり直し
   - `#ai-news` チャンネルにClaudeが招待されていない → Slackで`/invite @Claude`
   - Network accessが無効 → タスクを編集してEnvironmentを見直す

---

## 完成後の使い方

- **毎朝8時に自動で Slack にニュースが届く**
- 一時停止したい: タスク詳細の「Repeats」トグルをOFF
- 内容を変更したい: SKILL.md を編集して、GitHubにpush
  ```
  cd ~/Desktop/ai-news-reporter
  git add .
  git commit -m "設定を更新"
  git push
  ```
- 即時実行したい: タスク詳細の「Run now」

---

## 困ったときは

各パートで詰まったら、以下を教えてください:
- どのパートの、どの番号のステップか
- ターミナルや画面に表示されたエラーメッセージ
- スクリーンショットがあればなお良い

一つずつ解決していきましょう。
