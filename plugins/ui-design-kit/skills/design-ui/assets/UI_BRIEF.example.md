---
mode: auto
surface: auto
locales: []
design_doc: null
token_source: null
component_source: null
frontend_design: "auto"
density: auto
motion: auto
viewports: []
preserve: []
allow_changes: []
---

# UI Brief

design-ui用の任意の入力例。プロジェクトにUI_BRIEF.mdとして置き、分かっている内容だけ記入する。空欄・null・空配列は未指定であり、既存設定を削除しない。パスはこのファイルからの相対パスで書く。

## Purpose

対象ユーザー、主要タスク、何ができれば成功かを書く。

## Scope

対象画面、維持する機能・ブランド、変更してよい部分を書く。
modeは auto / extend / create / redesign / audit。監査だけならauditとする。

## Design references

既存テーマ・部品・承認済みデザインの参照先を書く。
token_sourceには値の正本、design_docには用途や方針の文書を指定する。
既存UIがある場合、新しい配色やフォントを記入する必要はない。
frontend_designは"auto"または"off"。YAMLでは文字列として引用符で囲む。autoでも未導入のSkillは自動インストールしない。

## Content and states

実際の文章、代表的なデータ、必要な状態、扱う言語を書く。
実績や顧客の声が未提供なら作らず、必要な素材として明示する。

## Verification

対象ブラウザ、検証幅、関連テストの既存コマンド、操作の成功条件を書く。
viewportsは検証幅であり、CSSブレークポイントの変更指示ではない。
