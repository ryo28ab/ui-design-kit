# Changelog

このKitの変更点と、案件側で必要な対応を記録します。版は `plugins/ui-design-kit/.claude-plugin/plugin.json` の `version` で管理します。

## 0.1.0 - 2026-09-15

初回リリース。

### 追加

- Skill `design-ui`（`plugins/ui-design-kit/skills/design-ui/`）
  - `SKILL.md`：文脈確定 → 基準の選択 → 表現設計 → 実装・検証の手順
  - `references/context.md`：外部設定の解決、優先順位、UI_BRIEF.mdの軽量契約
  - `references/interface-quality.md`：操作性・入力・状態・レイアウト・動きの品質基準
  - `references/japanese-ui.md`：日本語UIのフォント、改行・混植、入力、検証内容
  - `references/source-notes.md`：出典の役割と競合時の変換表
  - `assets/UI_BRIEF.example.md`、`assets/DESIGN.seed.md`：案件へコピーして使うひな形
  - `THIRD_PARTY_NOTICES.md`：同梱する第三者通知
- Claude Code用の配布カタログ `.claude-plugin/marketplace.json`（カタログ名 `team-ui-tools`）
- Claude Code用のプラグイン情報 `plugins/ui-design-kit/.claude-plugin/plugin.json`
- `README.md`、`docs/guide.md`（導入・設定ガイド）

### 案件側の対応

- 新規導入のため移行作業はありません。`docs/UI_BRIEF.md` と `docs/DESIGN.md` を各案件で作成してください。
- Anthropic frontend-design は同梱していません。併用する場合は独立したプラグイン／Skillとして導入してください。
