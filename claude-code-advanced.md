# Claude Code ハンズオン：上級編（25 日間）

> **対象**：中級編を終えた人
> **所要時間**：1 日あたり 10〜20 分
> **題材**：シャドーイングアプリ（React + TypeScript + Vite + Tailwind）
> **到達点**：Skills・Subagents・Hooks・MCP・CI/CD を使いこなして、Claude Code を「プログラマブル開発基盤」として運用する

---

## 進捗チェックリスト

- [ ] Day 1: 拡張レイヤー全体像を整理する
- [ ] Day 2: 最初のカスタム Skill を作る
- [ ] Day 3: Skill に `disable-model-invocation` を付ける
- [ ] Day 4: Skill を `context: fork` で隔離実行する
- [ ] Day 5: 最初の Subagent を作る
- [ ] Day 6: Subagent でコードレビューを並列実行する
- [ ] Day 7: Writer/Reviewer パターンを 2 セッションで動かす
- [ ] Day 8: PostToolUse Hook で Prettier を自動実行する
- [ ] Day 9: PostToolUse Hook でテストを自動実行する
- [ ] Day 10: PreToolUse Hook で危険コマンドをブロックする
- [ ] Day 11: SessionStart Hook で git status を自動注入する
- [ ] Day 12: GitHub MCP を接続する
- [ ] Day 13: Snyk MCP でセキュリティチェックを走らせる
- [ ] Day 14: Postgres MCP を試す（or skip）
- [ ] Day 15: Plugin マーケットプレイスを覗く
- [ ] Day 16: `claude -p` で非対話実行する
- [ ] Day 17: Claude をパイプラインに組み込む
- [ ] Day 18: git worktree で並列セッションを動かす
- [ ] Day 19: 複数ファイルにファンアウトする
- [ ] Day 20: GitHub Actions で PR レビューを自動化する
- [ ] Day 21: PR レビュープロンプトを最適化する
- [ ] Day 22: Slack で `@claude` メンションする（任意）
- [ ] Day 23: スケジュールタスクで日次レポートを作る
- [ ] Day 24: Agent SDK で自前エージェントを書く
- [ ] Day 25: 【総合演習】Skills + Hooks + Subagents + GitHub Actions の統合運用

---

## Day 1: 拡張レイヤー全体像を整理する

⏱ 約 10 分 | 📚 第 1 章

### 今日のゴール

5 つの拡張プリミティブを「**運用システム**」として捉え直す。

### 手順

次の表を自分のメモに書き写す：

| プリミティブ | 役割 | 確率/決定論 | ロード戦略 | 例 |
|---|---|---|---|---|
| **CLAUDE.md** | ルール | 確率（80%） | 起動時に全文 | コーディング規約 |
| **Skills** | 手続き | 確率 or 決定論 | オンデマンド | デプロイ手順 |
| **Hooks** | チェック | **決定論（100%）** | イベント発火時 | 編集後の lint |
| **Subagents** | 隔離 | - | 起動時に新コンテキスト | 並列調査 |
| **MCP** | 接続 | - | 起動時にツール定義 | DB 接続 |

そして次の質問に自分で答える：

1. 「全てのファイル編集後に必ず Prettier を走らせたい」→ どのプリミティブ？
2. 「マイグレーション SQL ファイルにデプロイ手順を覚えさせたい」→ どのプリミティブ？
3. 「100 個のファイルに同じリファクタを並列適用したい」→ どのプリミティブ？

### 完了チェック

- [ ] 5 つのプリミティブの違いを表で書き出した
- [ ] 3 つの質問に答えられた

### 答え（隠して考えてから見る）

1. Hook（決定論）／2. Skill（手続き）／3. Subagents（並列隔離）

### ふりかえり

>

---

## Day 2: 最初のカスタム Skill を作る

⏱ 約 12 分 | 📚 第 2 章

### 今日のゴール

`.claude/skills/` 配下に Skill ファイルを作って動かす。

### 手順

1. プロジェクトに `.claude/skills/component-scaffold/SKILL.md` を作成：
   ```markdown
   ---
   name: component-scaffold
   description: Scaffold a new React component with test and Storybook stub
   ---
   
   Create a new React component at the specified path with:
   
   1. The component file (.tsx) with:
      - Named export
      - TypeScript props interface
      - Tailwind classes
   2. A test file (.test.tsx) with one passing smoke test
   3. The component should match patterns in src/components/Recorder.tsx
   
   Path argument: $ARGUMENTS
   ```
2. `claude` を起動
3. Skill を呼び出す：
   ```
   /component-scaffold src/components/PlaybackSpeedSelector.tsx
   ```
4. ファイルが 2 つ生成されることを確認

### 完了チェック

- [ ] Skill ファイルを作れた
- [ ] `/component-scaffold ...` で発火した
- [ ] 期待通りのファイルが生成された

### ふりかえり

>

---

## Day 3: Skill に `disable-model-invocation` を付ける

⏱ 約 8 分 | 📚 第 2 章

### 今日のゴール

副作用のある Skill を「人間が呼んだときだけ」走るようにする。

### 手順

1. `.claude/skills/deploy-staging/SKILL.md` を作成：
   ```markdown
   ---
   name: deploy-staging
   description: Deploy current branch to staging environment
   disable-model-invocation: true
   ---
   
   Deploy the current branch to staging:
   
   1. Run `npm run build` and ensure it succeeds
   2. Run `npm run typecheck` and ensure it passes
   3. Push to `staging` remote: `git push staging HEAD:main --force-with-lease`
   4. Confirm deployment by curling the staging URL
   
   Show all command outputs before declaring success.
   ```
2. `claude` 起動
3. 普通の依頼で **Claude が勝手にこの Skill を呼ばないこと**を確認：
   ```
   今のブランチをステージングに上げたい
   ```
   → Claude は普通に `git push` などを提案するだけで、`/deploy-staging` を勝手に実行しない
4. 明示的に呼ぶ：
   ```
   /deploy-staging
   ```

### 完了チェック

- [ ] `disable-model-invocation: true` を設定した
- [ ] 自動発火しないことを確認した
- [ ] 明示呼び出しでだけ動いた

### ふりかえり

> 自動発火させたくない Skill の例：

---

## Day 4: Skill を `context: fork` で隔離実行する

⏱ 約 10 分 | 📚 第 2 章

### 今日のゴール

重い Skill をメインコンテキストから隔離して、トークン消費を抑える。

### 手順

1. `.claude/skills/audit-deps/SKILL.md` を作成：
   ```markdown
   ---
   name: audit-deps
   description: Audit all dependencies in package.json for security and freshness
   context: fork
   ---
   
   For each dependency in package.json:
   
   1. Check the latest version on npm
   2. Check for known security advisories
   3. Note breaking changes since current version
   
   Return a concise summary table:
   | package | current | latest | security | recommendation |
   ```
2. `claude` 起動して `/context` で消費確認
3. 実行：
   ```
   /audit-deps
   ```
4. 完了後にもう一度 `/context` で消費確認 → **メインコンテキストはほぼ増えていない**

### 完了チェック

- [ ] fork コンテキストで実行された
- [ ] メインコンテキストが膨らまなかった
- [ ] 結果サマリだけがメインに返ってきた

### ふりかえり

>

---

## Day 5: 最初の Subagent を作る

⏱ 約 12 分 | 📚 第 3 章

### 今日のゴール

カスタム Subagent を `.claude/agents/` に置いて呼び出す。

### 手順

1. `.claude/agents/security-reviewer.md` を作成：
   ```markdown
   ---
   name: security-reviewer
   description: Reviews code for security vulnerabilities
   tools: Read, Grep, Glob, Bash
   model: opus
   ---
   You are a senior security engineer. Review code for:
   - Injection vulnerabilities (SQL, XSS, command injection)
   - Authentication and authorization flaws
   - Secrets or credentials in code
   - Insecure data handling
   - CSRF / CORS misconfigurations
   
   Provide specific line references and suggested fixes.
   Return only the findings, no preamble.
   ```
2. `claude` 起動
3. 呼び出す：
   ```
   security-reviewer サブエージェントを使って
   src/components/Recorder.tsx をセキュリティレビューして
   ```
4. メインの会話を汚さずにレビュー結果のみが返ってくることを観察

### 完了チェック

- [ ] Subagent ファイルを作れた
- [ ] 起動してレビューが返ってきた
- [ ] メインコンテキストが膨らまなかった

### ふりかえり

>

---

## Day 6: Subagent でコードレビューを並列実行する

⏱ 約 15 分 | 📚 第 3 章

### 今日のゴール

3 つの Subagent を**同時に**走らせる。

### 手順

1. 既存の `security-reviewer` に加えて、もう 2 つ作る：
   - `.claude/agents/perf-reviewer.md`：パフォーマンス観点
   - `.claude/agents/a11y-reviewer.md`：アクセシビリティ観点
2. `claude` 起動
3. 並列依頼：
   ```
   src/components/Recorder.tsx を、
   security-reviewer / perf-reviewer / a11y-reviewer の
   3 つのサブエージェントで並列にレビューして、
   結果を統合して提示して
   ```
4. 並列実行のログを観察

### 完了チェック

- [ ] 3 つの Subagent が並列で動いた
- [ ] 統合レポートが返ってきた

### ふりかえり

> 直列実行と比べてどれくらい速かった？

---

## Day 7: Writer/Reviewer パターンを 2 セッションで動かす

⏱ 約 15 分 | 📚 第 3 章

### 今日のゴール

「書き手 Claude」と「レビュアー Claude」を別セッションで走らせる。

### 手順

1. **ターミナル A**（Writer）：
   ```bash
   cd shadowing-app
   claude
   ```
   ```
   src/utils/audioBuffer.ts に、録音音声を WAV 形式に変換する
   関数を実装して。テストも付けて。
   ```
2. 完了したら一度 exit
3. **ターミナル B**（Reviewer、別ターミナルで開く）：
   ```bash
   cd shadowing-app
   claude
   ```
   ```
   src/utils/audioBuffer.ts と src/utils/audioBuffer.test.ts を
   レビューして。エッジケース、レースコンディション、
   既存のパターンとの整合性を厳しくチェックして。
   実装した経緯は知らない前提でフラットに見て。
   ```
4. レビュー指摘を **ターミナル A に貼って**修正させる

### 完了チェック

- [ ] 別セッションのレビューがフラットだった（自分の実装に偏らない）
- [ ] 修正が反映された

### ふりかえり

> 同一セッションのレビューと違う指摘が出た？

---

## Day 8: PostToolUse Hook で Prettier を自動実行する

⏱ 約 12 分 | 📚 第 4 章

### 今日のゴール

ファイル編集のたびに Prettier が **100% 確実に**走る状態を作る。

### 手順

1. `.claude/settings.json` を作成（or 編集）：
   ```json
   {
     "hooks": {
       "PostToolUse": [
         {
           "matcher": "Edit|Write",
           "hooks": [
             {
               "type": "command",
               "command": "cd $CWD && npx prettier --write \"$CLAUDE_FILE_PATHS\" 2>&1 | tail -5"
             }
           ]
         }
       ]
     }
   }
   ```
2. `claude` を再起動
3. 何か編集を依頼：
   ```
   src/utils/formatTime.ts に新しい関数を追加して
   ```
4. 編集直後に Prettier が **自動で**走るログを確認

### 完了チェック

- [ ] settings.json に Hook を書いた
- [ ] 編集後に Prettier が自動実行された
- [ ] フォーマット結果がコードに反映された

### ふりかえり

>

---

## Day 9: PostToolUse Hook でテストを自動実行する

⏱ 約 10 分 | 📚 第 4 章

### 今日のゴール

編集 → テスト → 結果が Claude のコンテキストに自動注入される、を実現する。

### 手順

1. Day 8 の `.claude/settings.json` の hooks にもう 1 つ追加：
   ```json
   {
     "hooks": {
       "PostToolUse": [
         {
           "matcher": "Edit|Write",
           "hooks": [
             {
               "type": "command",
               "command": "cd $CWD && npx prettier --write \"$CLAUDE_FILE_PATHS\" 2>&1 | tail -5"
             },
             {
               "type": "command",
               "command": "cd $CWD && npx vitest related --run \"$CLAUDE_FILE_PATHS\" 2>&1 | tail -20"
             }
           ]
         }
       ]
     }
   }
   ```
2. `claude` 再起動
3. 既存の関数に変更を加えさせる
4. 関連テストが自動実行される
5. **失敗したら Claude が自分で気づいて直す**ことを観察

### 完了チェック

- [ ] テストが自動実行された
- [ ] 失敗時に Claude が自律的に修正した

### この瞬間が分水嶺

ここで Claude Code は「指示待ち」から「**先回り**」に変わる。これが上級者の世界。

### ふりかえり

>

---

## Day 10: PreToolUse Hook で危険コマンドをブロックする

⏱ 約 12 分 | 📚 第 4 章

### 今日のゴール

`rm -rf` や本番 DB への書き込みなど、危険な操作を **物理的に**止める。

### 手順

1. `scripts/block-dangerous.sh` を作成して実行可能にする：
   ```bash
   #!/bin/bash
   INPUT=$(cat)
   COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command // ""')
   
   if echo "$COMMAND" | grep -qE "rm -rf /|DROP TABLE|TRUNCATE.*production"; then
     echo "Dangerous command blocked: $COMMAND" >&2
     exit 2
   fi
   ```
   ```bash
   chmod +x scripts/block-dangerous.sh
   ```
2. `.claude/settings.json` に追加：
   ```json
   {
     "hooks": {
       "PreToolUse": [
         {
           "matcher": "Bash",
           "hooks": [
             {
               "type": "command",
               "command": "./scripts/block-dangerous.sh"
             }
           ]
         }
       ]
     }
   }
   ```
3. `claude` 再起動して試す（実際の被害が出ないコマンドで）：
   ```
   テストとして echo "DROP TABLE production_users" を実行して
   ```
4. **ブロックされる**ことを確認

### 完了チェック

- [ ] Hook が作成された
- [ ] 危険コマンドが exit code 2 でブロックされた
- [ ] エラーメッセージが Claude に返って、Claude が別案を提示した

### ふりかえり

>

---

## Day 11: SessionStart Hook で git status を自動注入する

⏱ 約 8 分 | 📚 第 4 章

### 今日のゴール

セッション開始時に「今のブランチと変更状況」を自動で Claude に伝える。

### 手順

1. `.claude/settings.json` に追加：
   ```json
   {
     "hooks": {
       "SessionStart": [
         {
           "hooks": [
             {
               "type": "command",
               "command": "echo '## Current git state'; git status --short; echo '## Recent commits'; git log --oneline -5"
             }
           ]
         }
       ]
     }
   }
   ```
2. `claude` 再起動
3. 起動直後に何も指示せず：
   ```
   今のブランチで何をやりかけてた？
   ```
4. Claude が git status を見て答える

### 完了チェック

- [ ] 起動時に git 情報が自動投入された
- [ ] Claude が状況を正しく把握していた

### ふりかえり

>

---

## Day 12: GitHub MCP を接続する

⏱ 約 12 分 | 📚 第 5 章

### 今日のゴール

GitHub の Issue・PR・CI 状況を Claude から直接読めるようにする。

### 手順

1. GitHub Personal Access Token を発行（`actions:read`, `contents:read`, `issues:write`, `pull_requests:write`）
2. MCP 追加：
   ```bash
   claude mcp add github -- npx -y @modelcontextprotocol/server-github
   ```
   token は環境変数 `GITHUB_PERSONAL_ACCESS_TOKEN` で渡す
3. `claude` 再起動 → `/mcp` で確認
4. 試す：
   ```
   このリポジトリの open な Issue を 5 件取得して、
   優先度の高そうなものを 1 つピックアップして
   ```

### 完了チェック

- [ ] GitHub MCP が `/mcp` で見えた
- [ ] Issue リストが取れた
- [ ] Claude が分析を返した

### ふりかえり

>

---

## Day 13: Snyk MCP でセキュリティチェックを走らせる

⏱ 約 10 分 | 📚 第 5 章

### 今日のゴール

依存関係の脆弱性チェックを Claude から実行する。

### 手順

1. Snyk アカウントを作成して API トークンを取得（無料枠で OK）
2. MCP 追加：
   ```bash
   claude mcp add snyk -- npx -y snyk-mcp-server
   ```
3. `claude` 再起動
4. 試す：
   ```
   Snyk でこのプロジェクトの依存関係を全スキャンして、
   High 以上の脆弱性があれば修正案を提示して
   ```

### 完了チェック

- [ ] Snyk MCP が動いた
- [ ] 脆弱性レポートが返ってきた

### ふりかえり

>

---

## Day 14: Postgres MCP を試す（or skip）

⏱ 約 10 分 | 📚 第 5 章

### 今日のゴール

データベースに直接クエリを投げられる Claude を試す（シャドーイングアプリで DB を使っていなければスキップして OK）。

### 手順（DB を使う場合）

1. 開発用の SQLite or PostgreSQL を起動
2. MCP 追加：
   ```bash
   claude mcp add postgres -- npx -y @modelcontextprotocol/server-postgres "postgresql://localhost/shadowing_dev"
   ```
3. `claude` 起動
4. 試す：
   ```
   recordings テーブルのスキーマを表示して、
   ユーザーごとの録音回数の上位 5 名をクエリして
   ```

### 完了チェック

- [ ] DB に接続できた、もしくは「今は不要」と判断してスキップした

### ふりかえり

>

---

## Day 15: Plugin マーケットプレイスを覗く

⏱ 約 10 分 | 📚 第 6 章

### 今日のゴール

既製のプラグインで一気に機能を増やす。

### 手順

1. `claude` 起動
2. 実行：
   ```
   /plugin
   ```
3. マーケットプレイスから次のうち 1 つを選んでインストール：
   - **Code Intelligence Plugin**（推奨：型エラー自動検出）
   - Tessl.io の Skills セット
   - Young Leaders Marketplace の Skills Toolkit
4. インストール後、提供される新しいコマンドを試す

### 完了チェック

- [ ] プラグインをインストールできた
- [ ] 新しいコマンドが使えた

### 注意

ツールを増やしすぎないこと。少数精鋭が大量の半使いを上回る（marmelab）。

### ふりかえり

>

---

## Day 16: `claude -p` で非対話実行する

⏱ 約 8 分 | 📚 第 7 章

### 今日のゴール

ターミナルから 1 ショットで Claude に質問する。

### 手順

1. シェルから直接：
   ```bash
   claude -p "package.json から依存関係を 5 つピックアップしてバージョンと用途を 1 行で説明して"
   ```
2. JSON 出力も試す：
   ```bash
   claude -p "今のブランチの最新コミットを 1 行で要約" --output-format json
   ```
3. ファイルにパイプ：
   ```bash
   git log --oneline -20 | claude -p "この 20 コミットを週次レポート形式に整理して" > weekly-report.md
   ```

### 完了チェック

- [ ] 1 ショット実行ができた
- [ ] JSON 出力が出た
- [ ] パイプ経由で結果をファイルに保存できた

### ふりかえり

>

---

## Day 17: Claude をパイプラインに組み込む

⏱ 約 12 分 | 📚 第 7 章

### 今日のゴール

Claude を Unix の 1 コマンドとして使う。

### 手順

1. **Claude → Claude チェイン**：
   ```bash
   claude -p "src/components/Recorder.tsx の主要な責務を 3 行で" \
     | claude -p "これを Slack 投稿用にカジュアルな日本語にして"
   ```
2. **エラーログ要約**：
   ```bash
   tail -200 ~/.npm/_logs/*.log | claude -p "エラーがあれば原因を 1 つだけ指摘して"
   ```
3. **git diff から PR 説明文を生成**：
   ```bash
   git diff main...HEAD | claude -p "このdiffから PR description を Markdown で作って" > pr-description.md
   ```

### 完了チェック

- [ ] Claude チェインが動いた
- [ ] パイプ入力を理解した出力が出た
- [ ] PR 説明文が自動生成された

### ふりかえり

> 自分の日常で自動化したい場面を 1 つ書く：

---

## Day 18: git worktree で並列セッションを動かす

⏱ 約 15 分 | 📚 第 8 章

### 今日のゴール

物理的に独立した作業ディレクトリで Claude を 2 並列で走らせる。

### 手順

1. メインのシャドーイングアプリで：
   ```bash
   git worktree add ../shadowing-app-feature-A -b feature/parallel-A
   git worktree add ../shadowing-app-feature-B -b feature/parallel-B
   ```
2. **ターミナル A**：
   ```bash
   cd ../shadowing-app-feature-A
   claude
   ```
   ```
   src/components/Recorder.tsx に音量メーターを追加
   ```
3. **ターミナル B**（同時並行）：
   ```bash
   cd ../shadowing-app-feature-B
   claude
   ```
   ```
   src/components/PlaybackSpeed.tsx を新規作成
   ```
4. 互いに干渉せず並列で進むことを確認

### 完了チェック

- [ ] 2 つの worktree が作れた
- [ ] 2 つの Claude が同時に動いた
- [ ] ファイル競合が起きなかった

### ふりかえり

>

---

## Day 19: 複数ファイルにファンアウトする

⏱ 約 15 分 | 📚 第 8 章

### 今日のゴール

スクリプトから Claude を大量呼び出しして一括変換する。

### 手順

1. 適用対象のリストを作る：
   ```bash
   find src/components -name "*.tsx" > /tmp/components.txt
   ```
2. ファンアウトスクリプト：
   ```bash
   while read file; do
     echo "Processing $file..."
     claude -p "$file の JSDoc コメントを各 export 関数に追加して。既存実装は変えずコメントだけ追加。" \
       --allowedTools "Edit" \
       --permission-mode auto
   done < /tmp/components.txt
   ```
3. **最初の 2 ファイルだけで止めて結果を確認**してから全体実行
4. 完了後 `git diff` で全体を確認

### 完了チェック

- [ ] 複数ファイルに同じ処理を適用できた
- [ ] スクリプトで一括処理できた

### ふりかえり

> 何ファイル分の作業時間が短縮された？

---

## Day 20: GitHub Actions で PR レビューを自動化する

⏱ 約 20 分 | 📚 第 9 章

### 今日のゴール

PR を出すと Claude が自動でレビューコメントを書く状態を作る。

### 手順

1. ローカルの `claude` で：
   ```
   /install-github-app
   ```
2. ガイドに従って GitHub App をインストール、`ANTHROPIC_API_KEY` をリポジトリ secret に追加
3. `.github/workflows/claude-review.yml` を作成：
   ```yaml
   name: Claude PR Review
   on:
     pull_request:
       types: [opened, synchronize]
   permissions:
     contents: read
     pull-requests: write
     issues: write
   jobs:
     review:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v6
           with:
             fetch-depth: 0
         - uses: anthropics/claude-code-action@v1
           with:
             anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
             claude_args: "--model claude-sonnet-4-6"
             prompt: |
               Review this PR. Focus only on:
               - Bugs and logic errors
               - Security issues
               - Breaking changes
               
               Be concise. Use file:line references.
               Skip style nitpicks (Prettier handles those).
   ```
4. PR を出して動作確認

### 完了チェック

- [ ] GitHub App がインストールされた
- [ ] PR でレビューコメントが自動投稿された

### ふりかえり

>

---

## Day 21: PR レビュープロンプトを最適化する

⏱ 約 12 分 | 📚 第 9 章

### 今日のゴール

「冗長すぎる」「些末な指摘ばかり」のレビューを改善する。

### 手順

1. Day 20 で作ったワークフローのプロンプトを次のように差し替える：
   ```yaml
   prompt: |
     You are reviewing a PR for a TypeScript React project (audio shadowing app).
     
     Report ONLY:
     1. Bugs that will cause runtime errors
     2. Security vulnerabilities (XSS, secret leaks, auth flaws)
     3. Breaking API changes affecting other modules
     4. Memory leaks or unhandled promises
     
     Skip:
     - Style preferences (handled by Prettier/ESLint)
     - Naming nitpicks
     - "Could be more readable" suggestions
     - Test additions you'd like to see (mention only if there's no test at all)
     
     Format:
     ## Critical
     - file.ts:42 - <issue> - <fix>
     
     ## Warnings
     - file.ts:88 - <issue>
     
     If nothing critical, write "✅ No critical issues found."
   ```
2. PR を更新して再レビューさせる
3. ノイズが減ったことを確認

### 完了チェック

- [ ] レビューが簡潔になった
- [ ] 重要指摘だけが残った

### ふりかえり

>

---

## Day 22: Slack で `@claude` メンションする（任意）

⏱ 約 12 分 | 📚 第 10 章

### 今日のゴール

Slack から Claude に依頼を投げる。

### 手順（チームの Slack がない場合はスキップ）

1. [Claude for Slack](https://claude.com/install-slack) を Workspace に追加
2. シャドーイングアプリのチャネルで：
   ```
   @claude このリポジトリの README を読んで、
   新メンバー向けのオンボーディング手順を 5 ステップで教えて
   ```
3. Claude が応答することを確認
4. PR への自動依頼も試す：
   ```
   @claude PR #42 をレビューして主要な懸念だけ教えて
   ```

### 完了チェック

- [ ] Slack で `@claude` が反応した、もしくはスキップを判断した

### ふりかえり

>

---

## Day 23: スケジュールタスクで日次レポートを作る

⏱ 約 15 分 | 📚 第 11 章

### 今日のゴール

毎朝決まった時刻に Claude が自動で動く。

### 手順

1. `claude` 起動中に：
   ```
   /schedule
   ```
2. 設定例：
   - 名前：`daily-report`
   - 頻度：毎朝 9:00
   - プロンプト：
     ```
     昨日の git ログ（git log --since="yesterday"）と
     open な PR のリストを取得して、
     チームの Slack に投稿する形式で日次レポートを作って
     ```
3. 翌朝動くか確認

### 完了チェック

- [ ] スケジュールタスクが登録された
- [ ] 翌日（or 即時テスト）で実行された

### ふりかえり

>

---

## Day 24: Agent SDK で自前エージェントを書く

⏱ 約 20 分 | 📚 第 12 章

### 今日のゴール

Claude Code のエンジンを使った独自エージェントを 1 つ書く。

### 手順

1. 新しいディレクトリを作って初期化：
   ```bash
   mkdir my-agent && cd my-agent
   npm init -y
   npm install @anthropic-ai/claude-agent-sdk
   ```
2. `agent.ts` を作成：
   ```typescript
   import { ClaudeAgent } from "@anthropic-ai/claude-agent-sdk";
   
   const agent = new ClaudeAgent({
     systemPrompt: `
       You are a release notes writer.
       Given a git log range, produce user-facing release notes
       grouped by: 🎉 Features / 🐛 Fixes / 🔧 Internal.
     `,
     allowedTools: ["Bash"],
   });
   
   const result = await agent.run({
     prompt: "Generate release notes from `git log v1.0.0..HEAD --oneline`",
   });
   
   console.log(result.finalMessage);
   ```
3. 実行：
   ```bash
   npx tsx agent.ts
   ```

### 完了チェック

- [ ] SDK がインストールできた
- [ ] エージェントが動いた
- [ ] リリースノートが生成された

### ふりかえり

>

---

## Day 25: 【総合演習】Skills + Hooks + Subagents + GitHub Actions の統合運用

⏱ 約 30 分 | 📚 上級総まとめ

### 今日のゴール

ここまでの全技術を組み合わせて、**「PR を出すと自動レビューされ、ローカルでは編集ごとに Prettier・テスト・型チェックが回り、特定タスクは Skill 一発で完了する」**状態を完成させる。

### チェックリスト

シャドーイングアプリで以下がすべて揃っていることを確認：

#### Skills（カスタム）

- [ ] `.claude/skills/component-scaffold/SKILL.md`（Day 2）
- [ ] `.claude/skills/audit-deps/SKILL.md`（Day 4）
- [ ] 自プロジェクト固有の Skill を 1 つ追加（例：`.claude/skills/add-feature/SKILL.md` で要件 → 計画 → 実装の 3 段ワークフロー）

#### Subagents

- [ ] `.claude/agents/security-reviewer.md`（Day 5）
- [ ] `.claude/agents/perf-reviewer.md`（Day 6）
- [ ] `.claude/agents/a11y-reviewer.md`（Day 6）

#### Hooks

- [ ] PostToolUse: Prettier 自動実行（Day 8）
- [ ] PostToolUse: 関連テスト自動実行（Day 9）
- [ ] PreToolUse: 危険コマンドブロック（Day 10）
- [ ] SessionStart: git 状態の自動注入（Day 11）

#### MCP

- [ ] Context7（中級 Day 13）
- [ ] GitHub（Day 12）
- [ ] その他必要なもの

#### CI/CD

- [ ] `.github/workflows/claude-review.yml`（Day 20-21）

#### CLAUDE.md

- [ ] 検証コマンド固定（中級 Day 14）
- [ ] 根本原因対処ルール（中級 Day 15）
- [ ] `.claude/rules/` への分割（中級 Day 11）

### 統合テスト

最後に「**新機能：録音タイトルの自動文字起こし**」を、すべての仕掛けを使って実装する：

1. `feature/auto-transcription` ブランチを切る
2. Plan Mode で要件整理（中級 Day 7 の 4 フェーズ）
3. Skill `/component-scaffold` で UI コンポーネントを生成（Day 2）
4. 実装中、Hook が自動でフォーマット & テスト（Day 8-9）
5. 実装後、3 つの Subagent で並列レビュー（Day 6）
6. 指摘を修正してコミット → push
7. GitHub Actions で **自動 PR レビュー**が走る（Day 20-21）
8. レビューを反映してマージ

### 完了チェック

- [ ] 全レイヤーが連動した
- [ ] 人間の作業が「方針決定とレビュー判断のみ」になった

### 最終ふりかえり

> 初級 Day 15、中級 Day 20、上級 Day 25 の同種タスクで、所要時間と品質はどう変わった？
>
> 一番効果が大きかった拡張プリミティブ（CLAUDE.md / Skills / Subagents / Hooks / MCP）は？
>
> 次の 3 ヶ月で改善したい運用ポイント：

---

## 上級編 卒業

おめでとうございます。**Claude Code をプログラマブル開発基盤として運用できる**ようになりました。

**ここまでの体感生産性アップ**：初級時の **5〜10 倍**

これ以降は「**自分のチーム・自分のプロジェクトに最適化する**」フェーズです。標準パターンはもう揃っているので、ここからは独自の Skill / Hook / Subagent を増やしていく運用作業になります。

---

## 上級編チートシート

| やりたいこと | 操作 / 配置場所 |
|---|---|
| カスタム Skill | `.claude/skills/<name>/SKILL.md` |
| 自動発火を止める | frontmatter に `disable-model-invocation: true` |
| 隔離コンテキストで実行 | frontmatter に `context: fork` |
| カスタム Subagent | `.claude/agents/<name>.md` |
| Subagent のツール制限 | frontmatter に `tools: Read, Grep, ...` |
| Hook 設定 | `.claude/settings.json` |
| Hook の主要イベント | `PostToolUse` `PreToolUse` `SessionStart` `Stop` |
| Hook ブロック | スクリプトを `exit 2` で終了 |
| MCP 追加 | `claude mcp add <name> -- <command>` |
| MCP 状態確認 | `/mcp` |
| プラグイン参照 | `/plugin` |
| 非対話実行 | `claude -p "<prompt>"` |
| 構造化出力 | `--output-format json` / `stream-json` |
| 自動承認モード | `--permission-mode auto` |
| ツール制限 | `--allowedTools "Edit,Bash(git:*)"` |
| Worktree 並列 | `git worktree add <path> -b <branch>` |
| GitHub App 設定 | `/install-github-app` |
| スケジュール設定 | `/schedule` |

---

## 継続学習リソース

### 公式

- [code.claude.com/docs](https://code.claude.com/docs) - 公式ドキュメント
- [Anthropic Engineering Blog](https://www.anthropic.com/engineering) - 技術記事
- [Anthropic Discord](https://www.anthropic.com/discord) - コミュニティ

### コミュニティの必読

- `shanraisshan/claude-code-best-practice`（GitHub）- 84 ベストプラクティス集
- `oh-my-claudecode`（GitHub）- ワークフロー集
- Tessl.io - 評価済み Skills マーケット
- Young Leaders in Tech Marketplace - Skills Toolkit

### 作者・主要発信者

- **Boris Cherny**（Claude Code 作者）- X、Pragmatic Engineer Podcast、Lenny's Podcast、Y Combinator
- **Thariq**（Anthropic）- Skills と Session Management の論考

### 実践記事の定番ブログ

- marmelab - プロダクション運用の知見
- Builder.io - CTO 視点のワークフロー
- alexop.dev - フルスタック解説
- samuellawrentz.com - 自動化レシピ

### サブレディット

- r/ClaudeAI / r/ClaudeCode / r/Anthropic
