# agent-skills

## review-quality

コードの正しさ、コメントの正確性、振る舞いを保つ簡素化を日本語でレビューします。[レビュー基準](REVIEW.md) と [スキル定義](.claude/skills/review-quality/SKILL.md) をClaude CodeとCodexで共有しています。

| 環境 | 対話画面での入力例 |
| --- | --- |
| Codex CLI・IDE拡張 | `$review-quality mainとの差分をレビューして` |
| Claude Code | `/review-quality main` |

### Codexで他のプロジェクトから使う

macOS・Linux・WSLでは、このリポジトリを手元にクローンし、クローンのルートで次を一度実行します。

```sh
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD/.claude/skills/review-quality" "$HOME/.agents/skills/"
```

レビュー対象のプロジェクトでCodexを起動し、`$review-quality 未コミットの変更をレビューして` と入力します。同梱の基準を参照するので、対象プロジェクトへのファイル追加は不要です。リンクを使う間はクローンを同じ場所に置いてください。

### 標準のレビューにも適用する

対象リポジトリのルートに `REVIEW.md` を置き、既存の基準があれば内容を統合します。Codexの標準レビューには、そのリポジトリの `AGENTS.md` に「コードレビューではルートの `REVIEW.md` を読み、記載の3観点を適用する」と追記します。Claude Code v2.1.333以降の標準 `/code-review` は既定ブランチ上のルートの `REVIEW.md` を参照します。
