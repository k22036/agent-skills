# agent-skills

`review-quality` は、バグ・明文規約違反、コメントの正確性、振る舞いを保つ簡素化の観点から差分を日本語でレビューします。[レビュー基準](REVIEW.md) · [スキル定義](.claude/skills/review-quality/SKILL.md)

`test-review` は、変更された挙動のテスト漏れと、既存テストの回帰検出力・保守性を日本語でレビューします。[スキル定義](.claude/skills/test-review/SKILL.md)

## インストール

**Claude Codeプラグイン**の場合は、Claude Codeの対話画面で実行します。

```text
/plugin marketplace add k22036/agent-skills
/plugin install agent-skills@k22036-skills
```

全プロジェクトで使う場合は `User` を選びます。現在のセッションに読み込むには `/reload-plugins` を実行します。

**Claude CodeとCodexの両方**で使う場合は、使うスキルの行をターミナルで実行します（Node.js 22.20以降）。

```sh
npx skills add k22036/agent-skills --skill review-quality -a claude-code -a codex -g
npx skills add k22036/agent-skills --skill test-review -a claude-code -a codex -g
```

プロジェクト単位で共有する場合は、リポジトリのルートで `-g` を外して実行します。

## 使い方

| インストール先 | コードレビュー | テストレビュー |
| --- | --- | --- |
| Claude Codeプラグイン | `/agent-skills:review-quality main` | `/agent-skills:test-review main` |
| Claude Code（`npx`） | `/review-quality main` | `/test-review main` |
| Codex CLI・IDE拡張 | `$review-quality mainとの差分をレビューして` | `$test-review mainとの差分のテストをレビューして` |

`main` は比較元です。PR番号を指定するとそのPRを、引数を省くと未コミットの変更を優先してレビューします。

## 標準レビューへの適用

対象リポジトリのルートに `REVIEW.md` を置き、既存の基準があれば統合します。Claude Code v2.1.333以降の `/code-review` は既定ブランチの `REVIEW.md` を参照します。Codexでは `AGENTS.md` に `REVIEW.md` の3観点を適用するよう追記します。

## レビュー基準の更新

`REVIEW.md` を編集したら同梱版に反映し、両方をコミットします。

```sh
cp REVIEW.md .claude/skills/review-quality/review-criteria.md
```

プラグインの更新を公開するときは、[plugin.json](.claude/.claude-plugin/plugin.json) のバージョンを上げます。
