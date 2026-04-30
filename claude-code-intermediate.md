# Claude Code ハンズオン：中級編（20 日間）

> **対象**：初級編を終えた人
> **所要時間**：1 日あたり 5〜15 分
> **題材**：シャドーイングアプリ（React + TypeScript + Vite + Tailwind）
> **到達点**：CLAUDE.md・Plan Mode・コンテキスト管理・検証ループを使いこなして、初級時の 2〜3 倍の生産性を出す

---

## 進捗チェックリスト

- [ ] Day 1: agentic loop を観察する
- [ ] Day 2: モデルを切り替える（Sonnet / Opus / `ultrathink`）
- [ ] Day 3: `/context` でコンテキスト消費を可視化する
- [ ] Day 4: `/compact` で会話を要約圧縮する
- [ ] Day 5: Plan Mode に入る
- [ ] Day 6: 計画を `Ctrl+G` で編集する
- [ ] Day 7: 探索 → 計画 → 実装 → コミットを 1 機能で通す
- [ ] Day 8: `/init` で CLAUDE.md を生成する
- [ ] Day 9: CLAUDE.md にルールを 5 行足してテストする
- [ ] Day 10: `@import` で外部ドキュメントを参照させる
- [ ] Day 11: `.claude/rules/` にパススコープルールを切り出す
- [ ] Day 12: バンドル済み Skill を使う
- [ ] Day 13: Context7 MCP でライブラリドキュメントを引く
- [ ] Day 14: 検証コマンドを CLAUDE.md に固定する
- [ ] Day 15: 「症状ではなく根本原因」プロンプトを書く
- [ ] Day 16: `claude --fork-session` で会話をフォークする
- [ ] Day 17: `/rename` でセッションに名前をつける
- [ ] Day 18: 画像をペーストして UI を実装させる
- [ ] Day 19: VS Code 拡張で差分を見ながら作業する
- [ ] Day 20: 【総合演習】停止ボタンを CLAUDE.md + Plan Mode で再実装する

---

## Day 1: agentic loop を観察する

⏱ 約 7 分 | 📚 第 1 章

### 今日のゴール

Claude Code が「コンテキスト収集 → 行動 → 検証」の 3 フェーズで動いていることを目で確認する。

### 手順

1. シャドーイングアプリで `claude` を起動
2. 次のように依頼：
   ```
   src/components/Recorder.tsx の中で、録音時間が
   30 秒を超えたら自動停止する機能を追加して。
   実装後に lint も通して。
   ```
3. **ツール呼び出しのログを観察する**：
   - **収集フェーズ**：`Read` で Recorder.tsx を読む
   - **行動フェーズ**：`Edit` で変更
   - **検証フェーズ**：`Bash` で `npm run lint` 実行
4. 各フェーズが何度も入り混じることを確認

### 完了チェック

- [ ] 3 つのフェーズすべてのツール呼び出しを目撃した
- [ ] フェーズが直線的でなく行き来することを観察した

### ふりかえり

>

---

## Day 2: モデルを切り替える

⏱ 約 5 分 | 📚 第 1 章

### 今日のゴール

タスクに応じてモデルを切り替える習慣をつける。

### 手順

1. `claude` 起動中で現在のモデルを確認：
   ```
   /model
   ```
2. 重い思考が必要なタスクには Opus に切り替え：
   ```
   /model opus
   ```
3. **`ultrathink` キーワード**を試す（モデルの推論努力を最大化）：
   ```
   ultrathink この録音アプリのアーキテクチャ全体を
   レビューして、5 年後にスケールしたときに
   ボトルネックになりそうな箇所を 3 つ挙げて
   ```
4. 軽いタスクに戻すときは Sonnet へ：
   ```
   /model sonnet
   ```

### 完了チェック

- [ ] モデルを切り替えられた
- [ ] `ultrathink` の出力が普通の質問より深いことを実感した

### 注意

Opus 1M context は 400k トークンを超えると精度が落ちるため、デフォルト使用は非推奨。アーキテクチャ判断などピンポイントで使う。

### ふりかえり

>

---

## Day 3: `/context` でコンテキスト消費を可視化する

⏱ 約 7 分 | 📚 第 2 章

### 今日のゴール

「コンテキストは限られたリソース」と体で理解する。

### 手順

1. `claude` を新規起動して即座に：
   ```
   /context
   ```
2. 起動直後の消費量を覚えておく（例：System 50k / Free 150k）
3. 重めの作業をやる：
   ```
   src/ 配下のすべての .tsx ファイルを読んで、
   全体のアーキテクチャを 1 段落で説明して
   ```
4. もう一度 `/context` で消費を確認
5. 起動直後との差を観察

### 完了チェック

- [ ] 起動直後と作業後の消費量の差を測れた
- [ ] System プロンプトが意外と多くを占めることを発見した

### ふりかえり

> 90% を超えるとどうなる？（後で観察）

---

## Day 4: `/compact` で会話を要約圧縮する

⏱ 約 7 分 | 📚 第 2 章

### 今日のゴール

長くなった会話を「圧縮」して継続できるようにする。

### 手順

1. Day 3 の続きで、コンテキストが 50% 以上埋まった状態にする
2. 焦点を絞った圧縮を実行：
   ```
   /compact 録音機能の実装に集中して残して
   ```
3. もう一度 `/context` で減ったことを確認
4. **比較のため** `/clear`（全消去）との違いを意識：
   - `/compact` → 主要決定とコードパターンは保持
   - `/clear` → 完全リセット

### 完了チェック

- [ ] `/compact` 後にコンテキストが減った
- [ ] 圧縮後も Claude が直前の文脈を覚えていた

### 使い分けの原則

- タスクが続いている → `/compact <focus>`
- 完全に別タスクへ → `/clear`

### ふりかえり

>

---

## Day 5: Plan Mode に入る

⏱ 約 5 分 | 📚 第 3 章

### 今日のゴール

Plan Mode の発動方法と挙動を確認する。

### 手順

1. `claude` 起動中で `Shift+Tab` を **2 回**押す
2. ステータスが `plan mode` に変わることを確認
3. 何か依頼してみる：
   ```
   録音した音声をローカルストレージに保存する機能を追加して
   ```
4. **コードは書かれず、計画だけが返る**ことを確認
5. `Shift+Tab` を 1 回押して通常モードに戻る

### 完了チェック

- [ ] Plan Mode に入れた
- [ ] コードが一切書かれないことを確認した
- [ ] 通常モードに戻れた

### ふりかえり

>

---

## Day 6: 計画を `Ctrl+G` で編集する

⏱ 約 8 分 | 📚 第 3 章

### 今日のゴール

Claude が出した計画を、自分の手で直してから実装させる。

### 手順

1. Plan Mode で次のように依頼：
   ```
   録音履歴一覧画面を新しいページとして追加する計画を立てて。
   コードはまだ書かないで。
   ```
2. 計画が出たら `Ctrl+G` を押す
3. エディタで計画ファイルが開く
4. **1 箇所だけ書き換える**（例：「Tailwind を使う」を「Tailwind + shadcn/ui を使う」に変更）
5. 保存して閉じると Claude が編集を反映する
6. 通常モードに戻して計画通り実装させる

### 完了チェック

- [ ] `Ctrl+G` でエディタが開いた
- [ ] 編集した計画が反映された
- [ ] 計画通りに実装された

### ふりかえり

> エディタで計画を直す価値はどこにあった？

---

## Day 7: 探索 → 計画 → 実装 → コミットを 1 機能で通す

⏱ 約 15 分 | 📚 第 3 章

### 今日のゴール

公式が推奨する 4 フェーズワークフローを 1 機能で通す。

### 手順

1. **探索フェーズ**（Plan Mode）：
   ```
   src/components/ 配下を読んで、既存の録音コンポーネントの
   実装パターンと状態管理方針を要約して。コードは書かないで。
   ```
2. **計画フェーズ**（Plan Mode 継続）：
   ```
   そのパターンを踏襲して「再生速度切り替え（0.5x / 1x / 1.5x）」
   ボタンを追加する計画を作って。
   コードはまだ書かないで（don't implement yet）。
   ```
3. `Ctrl+G` で計画を確認・微調整
4. **実装フェーズ**（通常モード）：
   ```
   その計画を実装して、npm run lint を通すまで完了させて
   ```
5. **コミットフェーズ**：
   ```
   説明的なメッセージでコミットして
   ```

### 完了チェック

- [ ] 4 フェーズすべて通った
- [ ] 計画段階で「ここはこうしてほしい」を直せた
- [ ] 実装が一発で動いた

### ふりかえり

> 計画なしでいきなり実装させた場合と比べて何が違った？

### 重要な合言葉

「**don't implement yet**」を計画フェーズに必ず入れる。これがないと Claude は計画を出した直後に書き始めてしまう。

---

## Day 8: `/init` で CLAUDE.md を生成する

⏱ 約 8 分 | 📚 第 4 章

### 今日のゴール

CLAUDE.md のひな型をプロジェクトに置く。

### 手順

1. シャドーイングアプリのルートで `claude` 起動
2. 実行：
   ```
   /init
   ```
3. Claude がプロジェクトを分析して `CLAUDE.md` を提案する
4. 中身を確認して承認
5. 生成された `CLAUDE.md` をエディタで開いて眺める
6. Git にコミット

### 完了チェック

- [ ] CLAUDE.md がプロジェクトルートに生成された
- [ ] ビルドコマンド・テストコマンドが書かれていることを確認
- [ ] コミットした

### ふりかえり

>

---

## Day 9: CLAUDE.md にルールを 5 行足してテストする

⏱ 約 10 分 | 📚 第 4 章

### 今日のゴール

CLAUDE.md は「**確率的（80% 遵守）**」であることを体感する。

### 手順

1. CLAUDE.md に次の 5 行を追加してコミット：
   ```markdown
   # Code style
   - Use named exports, not default exports
   - Tailwind classes should be sorted with `prettier-plugin-tailwindcss`
   - All async functions must have explicit return types
   - Avoid `any`, prefer `unknown` for unsafe casts
   - Keep components under 200 lines
   ```
2. `claude` を **新規起動**（CLAUDE.md は起動時にのみ読み込まれる）
3. 何か新コンポーネントを作らせる：
   ```
   src/components/PlayList.tsx を新規作成して、
   録音履歴を表示する基本実装をして
   ```
4. **ルールが守られているか観察**：
   - named export か？
   - 戻り値型は明示されているか？
   - 200 行以内か？
5. 守られていなかったら「CLAUDE.md のルールを再確認して直して」と指示

### 完了チェック

- [ ] 5 行のルールを足した
- [ ] 大半のルールが自動で守られた
- [ ] 守られなかったルールも指摘で直った

### 学び

CLAUDE.md は **確率的**（守られる確率 ≒ 80%）。100% 守らせたいものは中級 Day 14 / 上級 Day 8〜11 の Hooks で実現する。

### ふりかえり

>

---

## Day 10: `@import` で外部ドキュメントを参照させる

⏱ 約 7 分 | 📚 第 4 章

### 今日のゴール

CLAUDE.md を肥大化させずに詳細ドキュメントへリンクする。

### 手順

1. `docs/audio-architecture.md` という別ファイルを作って、録音周りの設計メモを書く（簡単で OK）
2. CLAUDE.md に次のように追加：
   ```markdown
   # Audio architecture
   When working on recording or playback, first read @docs/audio-architecture.md
   ```
3. `claude` を新規起動
4. 録音関連のタスクを依頼：
   ```
   録音中の波形ビジュアライザを追加して
   ```
5. Claude が `docs/audio-architecture.md` を **自動で読みに行く**ことを観察

### 完了チェック

- [ ] 外部 md が自動参照された
- [ ] CLAUDE.md は短いままにできた

### ふりかえり

>

---

## Day 11: `.claude/rules/` にパススコープルールを切り出す

⏱ 約 10 分 | 📚 第 4 章

### 今日のゴール

CLAUDE.md が肥大化する前に分割する。

### 手順

1. プロジェクトルートに `.claude/rules/` ディレクトリを作る
2. `.claude/rules/components.md` を作成：
   ```markdown
   ---
   paths:
     - "src/components/**/*.tsx"
   ---
   - Components should accept props through destructuring
   - Use `useCallback` for functions passed to child components
   - Prefer composition over prop drilling
   ```
3. CLAUDE.md からコンポーネント関連のルールを削除（重複させない）
4. `claude` を新規起動
5. `src/components/` 配下を編集するタスクを投げて、ルールが効いていることを確認
6. `src/utils/` の編集ではこのルールが**効かない**ことも観察

### 完了チェック

- [ ] パススコープ付きルールを作れた
- [ ] 該当パスでだけルールがロードされた
- [ ] CLAUDE.md がスリムになった

### ふりかえり

>

---

## Day 12: バンドル済み Skill を使う

⏱ 約 5 分 | 📚 第 5 章

### 今日のゴール

最初から入っている Skill を試す。

### 手順

1. `claude` 起動中に利用可能なスキル一覧を確認：
   ```
   /
   ```
2. バンドル済みの `/simplify` を試す：
   ```
   /simplify src/components/Recorder.tsx
   ```
3. `/debug` も試す：
   ```
   /debug 録音停止後に再生ボタンが表示されないバグがある
   ```

### 完了チェック

- [ ] スラッシュコマンド一覧で Skill が見えた
- [ ] バンドル済み Skill が動いた

### ふりかえり

>

---

## Day 13: Context7 MCP でライブラリドキュメントを引く

⏱ 約 10 分 | 📚 第 5 章

### 今日のゴール

ハルシネーションを防ぐ最強ツール **Context7** を導入する。

### 手順

1. Claude を一旦終了
2. Context7 MCP を追加：
   ```bash
   claude mcp add context7 -- npx -y @upstash/context7-mcp
   ```
3. `claude` を再起動
4. `/mcp` で Context7 が認識されているか確認
5. MediaRecorder API のドキュメントを正確なバージョンで引かせる：
   ```
   Context7 で MediaRecorder API の最新仕様を確認してから、
   src/components/Recorder.tsx に「録音中のミュート/アンミュート」
   機能を追加して
   ```

### 完了チェック

- [ ] Context7 が `/mcp` 一覧に出た
- [ ] Claude が Context7 経由で公式ドキュメントを参照した
- [ ] API 名のハルシネーションがなかった

### ふりかえり

> Context7 を使う前と後で、API ハルシネーションはどう変わった？

---

## Day 14: 検証コマンドを CLAUDE.md に固定する

⏱ 約 8 分 | 📚 第 6 章

### 今日のゴール

「実装後に必ず lint と test を実行する」ルールを Claude に染み込ませる。

### 手順

1. CLAUDE.md に次のセクションを追加：
   ```markdown
   # Verification (must run after every code change)
   - `npm run lint` - must pass with zero errors
   - `npm run typecheck` - must pass with zero errors
   - `npx vitest run` - run only tests related to changed files
   - Show the output of each command before declaring the task done
   ```
2. `claude` を新規起動
3. 何でもいいので変更を依頼：
   ```
   src/utils/formatTime.ts に hh:mm:ss 形式の整形関数を追加して
   ```
4. Claude が **依頼してないのに自動で lint/typecheck/test を回す**ことを確認

### 完了チェック

- [ ] 自動で検証コマンドが走った
- [ ] エラーがあれば自動で直してから再実行された
- [ ] 「タスク完了」と言う前に検証ログが提示された

### ふりかえり

>

---

## Day 15: 「症状ではなく根本原因」プロンプトを書く

⏱ 約 10 分 | 📚 第 6 章

### 今日のゴール

Claude が「テストを抑制して通す」「エラーを catch して握りつぶす」のを防ぐ。

### 手順

1. わざと壊れた状態を作る：
   - 既存のテストを 1 つ修正して、わざと失敗させる
2. 普通に依頼：
   ```
   テストが失敗してる。直して
   ```
3. Claude が `expect` を緩めるなど症状抑制をしようとしたら止める
4. 言い換える：
   ```
   テスト失敗の根本原因を調べて。
   テストを書き換えて通すのではなく、実装側を直して。
   テスト側を修正したい場合は、なぜ修正が必要かを先に説明して。
   ```
5. 違いを観察

### 完了チェック

- [ ] 症状抑制と根本原因対処の違いを目撃した
- [ ] 根本原因の依頼で、より深い修正が行われた

### CLAUDE.md にも入れておく

```markdown
# Debugging
- Always address root causes, never suppress symptoms
- Don't loosen test assertions to make them pass
- Don't catch and ignore exceptions without explanation
```

### ふりかえり

>

---

## Day 16: `claude --fork-session` で会話をフォークする

⏱ 約 8 分 | 📚 第 8 章

### 今日のゴール

「ここから別アプローチを試したい」を実現する。

### 手順

1. シャドーイングアプリで何か実装を進めた状態にする
2. 一度 `exit`
3. その時点までの会話を **保ったまま別ブランチ**として再開：
   ```bash
   claude --continue --fork-session
   ```
4. フォークしたセッションで別アプローチを試す（例：ライブラリを別のものに置き換える）
5. うまくいかなければ元のセッションに戻れる：
   ```bash
   claude --resume
   ```

### 完了チェック

- [ ] フォークしたセッションが新しい ID を持った
- [ ] 元のセッションは無傷のまま残っていた

### ふりかえり

> どんな場面でフォークが有効？

---

## Day 17: `/rename` でセッションに名前をつける

⏱ 約 3 分 | 📚 第 8 章

### 今日のゴール

セッションを「ブランチのように」管理する。

### 手順

1. `claude` 起動中で：
   ```
   /rename feature-stop-button
   ```
2. `exit` してから `claude --resume`
3. セッション一覧で名前が表示されることを確認
4. もう 1 つ別の作業を始めて、別の名前をつける（例：`refactor-recorder-state`）

### 完了チェック

- [ ] 名前付きセッションを作れた
- [ ] resume 画面で名前で識別できた

### ふりかえり

>

---

## Day 18: 画像をペーストして UI を実装させる

⏱ 約 10 分 | 📚 第 9 章

### 今日のゴール

スクリーンショットを直接渡して UI を実装させる。

### 手順

1. シャドーイングアプリの参考にしたい UI のスクリーンショットを 1 枚用意（任意のアプリで OK）
2. `claude` 起動中に **画像をターミナルにドラッグ&ドロップ** または **クリップボードからペースト**
3. 続けて指示：
   ```
   この画像のような波形ビジュアライザを
   src/components/Waveform.tsx として実装して。
   既存のスタイル（Tailwind）に合わせる。
   ```
4. 実装が画像とどれくらい近いか確認
5. 違いを伝えて反復：
   ```
   画像と比べてバーの間隔が広すぎる。詰めて
   ```

### 完了チェック

- [ ] 画像を渡せた
- [ ] 画像を理解した実装が出た
- [ ] 反復で画像に近づけられた

### ふりかえり

>

---

## Day 19: VS Code 拡張で差分を見ながら作業する

⏱ 約 10 分 | 📚 第 10 章

### 今日のゴール

ターミナル + VS Code のハイブリッド運用を試す。

### 手順

1. VS Code に [Claude Code 拡張](vscode:extension/anthropic.claude-code) をインストール
2. シャドーイングアプリを VS Code で開く
3. 統合ターミナル（Ctrl+`）で `claude` を起動
4. 何か変更を依頼：
   ```
   src/utils/formatTime.ts のテストを追加して
   ```
5. 変更が **エディタ内でインライン差分表示**されることを確認
6. エディタ上で承認/拒否

### 完了チェック

- [ ] 拡張がインストールできた
- [ ] インライン差分が表示された
- [ ] エディタ上で変更を承認できた

### ふりかえり

> ターミナルだけのときと比べて何が便利？

---

## Day 20: 【総合演習】停止ボタンを CLAUDE.md + Plan Mode で再実装する

⏱ 約 20 分 | 📚 中級総まとめ

### 今日のゴール

初級 Day 15 でやった「停止ボタン追加」を、中級で学んだ全技術を使って再実装する。**ビフォー/アフターの差を体感する**。

### 制約（初級時との違い）

| 要素 | 初級 Day 15 | 中級 Day 20 |
|---|---|---|
| CLAUDE.md | なし | あり（5 行ルール + 検証コマンド） |
| Plan Mode | 使わない | 使う（探索→計画→実装→コミット） |
| 検証ループ | 手動 | CLAUDE.md で自動 |
| Context7 | なし | あり |
| 計画編集 | なし | `Ctrl+G` で直す |

### 手順

1. 新しいブランチ：`feature/stop-button-v2`
2. `claude` を新規起動して `Shift+Tab` × 2 で Plan Mode へ
3. 探索：
   ```
   src/components/Recorder.tsx の現状の実装パターンを調べて。
   コードは書かないで。
   ```
4. 計画：
   ```
   ultrathink その上で、停止ボタンを追加する計画を作って。
   - MediaRecorder の API は Context7 で確認すること
   - 停止後に audio で再生できる状態まで含める
   - 既存パターンを踏襲する
   コードはまだ書かないで（don't implement yet）。
   ```
5. `Ctrl+G` で計画を確認、必要に応じて編集
6. 通常モードに戻して実装：
   ```
   この計画を実装して
   ```
7. CLAUDE.md の検証コマンド（lint/typecheck/test）が **自動で走る**ことを確認
8. コミット & プッシュ

### 完了チェック

- [ ] 4 フェーズワークフロー通りに進んだ
- [ ] Context7 で MediaRecorder API を確認した
- [ ] 検証コマンドが自動で走った
- [ ] 一発で動いた（or 修正が初級時より圧倒的に少なかった）

### ふりかえり（複数行で OK）

> 初級 Day 15 と比べてどれくらい速くなった？
>
> 一番効いた技術はどれ？
>
> 上級で改善したいこと：

---

## 中級編 卒業

おめでとうございます。ここまでで「Claude Code をコントロールできる」状態になりました。

**ここまでの体感生産性アップ**：初級時の **2〜3 倍**

**次は上級編へ**：Skills・Subagents・Hooks・MCP・並列実行・CI/CD で、Claude Code を「**プログラマブル開発基盤**」として運用する。生産性は **5〜10 倍** へ。

---

## 中級編チートシート

| やりたいこと | 操作 |
|---|---|
| Plan Mode に入る | `Shift+Tab` × 2 |
| auto-accept edits | `Shift+Tab` × 1 |
| 計画をエディタで編集 | `Ctrl+G` |
| コンテキスト消費確認 | `/context` |
| 焦点を絞った圧縮 | `/compact <focus>` |
| モデル切替 | `/model opus` `/model sonnet` |
| 推論強化 | プロンプト先頭に `ultrathink` |
| MCP 確認 | `/mcp` |
| MCP 追加 | `claude mcp add <name> -- <command>` |
| 会話をフォーク | `claude --continue --fork-session` |
| セッション命名 | `/rename <name>` |
| 計画フェーズの合言葉 | プロンプトに `don't implement yet` |
| プロジェクト初期化 | `/init` |
