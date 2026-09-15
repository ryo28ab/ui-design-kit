# UI Design Kit

既存UIの改善と新規画面の設計に使う、チーム共通のルールです。
各自のローカルのClaude Code / Codexで使います。
案件のブランド・利用者・制約は、案件側のUI_BRIEF.mdとDESIGN.mdで指定します。

## Claude Codeへ導入

チームリポジトリへの閲覧権限とGit認証を用意し、Claude Codeで実行します。

```text
/plugin marketplace add https://github.com/YOUR_ORG/ui-design-kit.git
/plugin install ui-design-kit@team-ui-tools
```

## 最初の依頼

案件のdocs/UI_BRIEF.mdとdocs/DESIGN.mdを用意してから実行します。

```text
/ui-design-kit:design-ui docs/UI_BRIEF.mdとdocs/DESIGN.mdを読み、
対象画面を監査して改善案を出してください。今回はコードを変更しないでください。
```

## 詳しい使い方

- [導入・設定ガイド](docs/guide.md)：Codexへの導入、既存プロジェクトへの導入、記入例
- [UI_BRIEFのひな形](plugins/ui-design-kit/skills/design-ui/assets/UI_BRIEF.example.md)
- [DESIGNのひな形](plugins/ui-design-kit/skills/design-ui/assets/DESIGN.seed.md)
- [出典とルールの調整方針](plugins/ui-design-kit/skills/design-ui/references/source-notes.md)
- [更新履歴](CHANGELOG.md)

Anthropic frontend-designは独立したSkillとして併用できます。導入方法はガイドにあります。
案件固有のルールは案件の文書へ、汎用ルールの改善はこのリポジトリへ提案してください。
