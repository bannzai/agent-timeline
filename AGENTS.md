# agent-timeline

Claude Code / Codex のセッションを X のタイムライン風に表示する localhost の Web アプリ。投稿はセッションの発言、スレッドは会話、返信はそのセッションへの指示になる。OSS (MIT) で、ドキュメントとコードのコメントは日本語で書く (`documents/DIRECTION.md`「決めたこと」2026-10-04)。

## 文書

- `documents/DIRECTION.md`: なぜ作るか・何で判定するか・MVP に必要な機能の正。ここで決まっていない事項は agent が決めて「決めたこと」の表に記録する
- `documents/PROJECT.md`: 要件と制約の正。設計の決定を変える時は同じ変更の中で更新する

## 検証

ビルド・テスト・ブラウザをどのマシンで動かすかは、このリポジトリでは決めず、ユーザー設定 (`~/.claude/CLAUDE.md` と、verify skill `~/.claude/skills/verify/SKILL.md` の「実行場所の判定」、agent-browser skill `~/.claude/skills/agent-browser/SKILL.md` の「ローカル / リモート (webtunnel) の使い分け」) に従う。下は、このリポジトリに固有の入口だけを書く。

- ブランチを push して PR を作ると、PR ごとに CI が動く。PR の無いブランチで動かす時: `gh workflow run ci.yml --ref <ブランチ>`
- CI の手順が検証コマンドになる: `npm ci` → `npm run lint` → `npm run format:check` → `npm run typecheck` → `npm run build` → `npm test`。E2E (`npm run test:e2e`。どのマシンで動かしても `fixtures/` の合成セッションと偽の `tmux`・`ps` を読む `e2e/playwright.config.ts` の設定で起動する) は PR ごとには動かさない。CI で動かす時は `gh workflow run e2e.yml --ref <ブランチ>` で起動する (`.github/workflows/e2e.yml`。E2E を PR の必須チェックにしない方針は bannzai/castle の setup-ci skill)
- 引数なしの `make` は、人が手で動作確認するための入口で、ビルドしてサーバーを起動し http://127.0.0.1:7878 をブラウザで開く (`Makefile` の `web`)。検査・テストは含めず CI が行う
- `make` の画面は本物のセッション (`~/.claude/projects`・`~/.codex/sessions`) を表示する。スクリーンショットを撮って commit・PR・issue に載せる時は、`make` ではなく `npm run start:fixtures` で `fixtures/` の合成セッションを表示したアプリから撮る (このリポジトリは public で、本物のログは非公開のコード・個人情報・secret を含むため。`.claude/rules/synthetic-fixtures.md`)
- 結果を待って読む: `gh pr checks <PR> --watch`。失敗は `gh run view <run ID> --log-failed`
- CI の E2E で画面を確かめる時: dispatch で起動した E2E の run が Playwright の出力 (スクリーンショットを含む) を `e2e-screenshots` artifact として上げる。dispatch の run は PR の checks に出ず、artifact は E2E が失敗しても上がるため、成否は `gh workflow run e2e.yml --ref <ブランチ>` が出力する run の URL の末尾の run ID を `gh run watch <run ID> --exit-status` に渡して確かめる (dispatch は `e2e.yml` が default ブランチにある時だけ受け付けられる)。`gh run download <run ID> -n e2e-screenshots -D ./tmp/e2e-screenshots-<run ID>` で取得し、PNG を Read して画面を判断する
- 画面の振る舞いを足す時は、`e2e/tests/` の E2E テストでその画面を操作し、`testInfo.outputPath(...)` にスクリーンショットを保存する。そのスクリーンショットが変更の証拠になる
- CI には本物のセッションのログが無い。テストと E2E は、ログのルートを差し替える環境変数を通して `fixtures/` の合成セッションを読む (`.claude/rules/synthetic-fixtures.md`)
- webtunnel (GitHub Actions の runner 上の Chromium) で手で画面を操作して確かめる時: `WEBTUNNEL_REPO=bannzai/agent-timeline` でセッションを起動すると、runner が `npm run start:fixtures` で `fixtures/` の合成セッションを表示したアプリを起動する (`.github/workflows/browser-session.yml`)。public リポジトリでは録画とスクリーンショットの artifact が公開されるため、本物のセッションを表示しない
- 本物のセッションへの返信には tmux と動いているエージェントが要り、CI には無い。CI では環境変数 `AGENT_TIMELINE_TMUX`・`AGENT_TIMELINE_PS` で差し替えた偽の `tmux` と `ps` (`fixtures/fake-commands/`) で確認し、本物のセッションでの確認は「ユーザー作業の一覧」issue に載せた人間の確認で行う

<!-- ai-review-config begin -->
<!--
このブロックは自動生成です。直接編集せず、テンプレートを更新してから再生成してください。
内容は AI コードレビュー時の挙動指示であり、コードベース自体への規約ではありません。
-->

## レビュー時の応答スタイル

- 応答は日本語で行う

## レビュー範囲外

以下は自動レビューで指摘しない (別の検出経路があるため):

- コンパイルエラー・型エラー (ローカル/CI のビルドで検出される)
- Lint/フォーマット違反 (リンター・フォーマッターで検出される)
<!-- ai-review-config end -->
