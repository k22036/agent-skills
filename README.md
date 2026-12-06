# agent-skills

`review-quality` は、コードの正しさ、コメントの正確性、振る舞いを保つ簡素化を日本語でレビューします。[レビュー基準](REVIEW.md) と [スキル定義](.claude/skills/review-quality/SKILL.md) を公開しています。

## Claude Codeにインストール

Claude Codeの対話画面で、次の2行を順番に実行します。インストール範囲は、全プロジェクトで使う場合はUserを選びます。

```text
/plugin marketplace add k22036/agent-skills
/plugin install agent-skills@k22036-skills
```

必要に応じて `/reload-plugins` で現在のセッションに読み込みます。レビューしたいプロジェクトで次を実行します。

```text
/agent-skills:review-quality main
```

上の例では、`main` と現在のブランチの共通祖先から、現在の `HEAD` までの変更をレビューします。引数を省くと未コミットの変更を優先し、PR番号を渡すとそのPRをレビューします。レビュー基準はプラグインに同梱されています。このコマンドで、標準の `/code-review` が重視するバグと明文規約違反を確認し、コメントの正確性と振る舞いを保つ簡素化も確認します。

## Claude CodeとCodexにまとめてインストール

短い呼び出し名を使いたい場合、または両方に導入したい場合は、ターミナルで次を実行します。こちらを使う場合、上のマーケットプレイス登録は不要です。Node.js 22.20以降が必要です。

```sh
npx skills add k22036/agent-skills --skill review-quality -a claude-code -a codex -g
```

`-g` は個人用のインストールです。プロジェクト単位で共有する場合は、対象リポジトリのルートで `-g` を外して実行します。

| 環境 | 対話画面での入力例 |
| --- | --- |
| Claude Code | `/review-quality main` |
| Codex CLI・IDE拡張 | `$review-quality mainとの差分をレビューして` |

## 標準のレビューにも適用する

対象リポジトリのルートに [REVIEW.md](REVIEW.md) を置き、既存の基準があれば内容を統合します。Codexの標準レビューには、そのリポジトリの `AGENTS.md` に「コードレビューではルートの `REVIEW.md` を読み、記載の3観点を適用する」と追記します。Claude Code v2.1.333以降の標準 `/code-review` は既定ブランチ上のルートの `REVIEW.md` を参照します。

## レビュー基準を更新するとき

原本の `REVIEW.md` を更新したら、次のコマンドで配布用のファイルに反映し、両方をコミットします。配布版はスキル単体でも参照できるよう実ファイルを収録しています。Claude Codeプラグインとして更新を公開するときは `.claude/.claude-plugin/plugin.json` のバージョンも上げます。

```sh
cp REVIEW.md .claude/skills/review-quality/review-criteria.md
```
