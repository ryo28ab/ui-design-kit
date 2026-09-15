# Sources and normalized rules

確認日：2026-09-11。これは4資料を軸とした独自の編集・判断方針であり、各公開者の公式統合Skillではない。原文の全文を同梱・結合したものではない。

## 役割と出典

| 出典 | 採用する役割 | 採用しない解釈 |
| --- | --- | --- |
| [Google Labs DESIGN.md spec](https://github.com/google-labs-code/design.md/blob/main/docs/spec.md) | 値と使用理由を分け、必要に応じてGoogle形式でプロジェクト仕様を表現する | 全案件共通の固定テーマ、サンプル値の強制、既存トークンの自動移行 |
| [Vercel Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines/blob/main/AGENTS.md) | 操作性・状態・レイアウト・性能の検討観点 | 全MUSTを普遍的な規格として扱うこと |
| [Anthropic frontend-design](https://github.com/anthropics/claude-code/blob/main/plugins/frontend-design/skills/frontend-design/SKILL.md) | 独立したSkillによる表現設計 | 本Skillへの原文複製、プロジェクト制約を越える自由 |
| [日本語向けDESIGN.md](https://github.com/kzhrknt/awesome-design-md-jp/blob/main/template/DESIGN.md) | 和文フォント・混植・改行・表示確認の観点 | テンプレートのCSSと推奨数値を全画面へ一括適用 |

Anthropicには [anthropics/skills の独立パッケージ](https://github.com/anthropics/skills/tree/main/skills/frontend-design) もある。別の配布経路・更新時点で本文が一致するとは仮定せず、利用環境で実際に読んだ版を使う。未導入なら利用したと報告しない。本Skillは上流版を勝手に導入・更新しない。

## 競合時の変換表

| 元資料にある選択肢・指示 | このSkillでの扱い |
| --- | --- |
| 型に収まらない独自性・大胆な表現 | ブリーフ内で自由な軸にだけ使う。操作や既存ブランドを崩す理由にしない |
| 例示された色数・フォント数・余白スケール | 初期提案の例。既存値の制限や固定デフォルトにはしない |
| 見出しの字間・行長等の欧文的な処理 | 和文では字形・用途・実画面から調整する |
| 純黒を使わない | 削除。配色と視認性を評価する |
| 本文へbreak-allまたはkeep-allを推奨 | 通常の改行から開始し、長いID等だけ必要に応じて調整する |
| 日本語本文は広い行間 | 長文の初期案として採用し、表や単行ラベルは別に扱う |
| 44pxを単にWCAG基準とする | AAの24px要件・例外と、44pxの推奨／AAA要件を区別する |
| APCAをWCAG 2より優先 | WCAG適合判定を置き換えない |
| 全入力をtrimする | 入力契約で判断する。パスワード・コード等を勝手に変更しない |
| Enterで送信 | IME確定・複数行入力・既存操作の意味を優先する |
| 全状態をURLへ保存 | 再訪・共有に有用な非機密状態に限定して検討する |
| 常に楽観的更新 | 可逆性と失敗回復で判断する |
| 50件超は仮想化、更新APIは500ms未満 | 固定の合格基準にせず実測と対象機器で判断する |
| transform / opacity以外はアニメーション禁止 | 優先手段として採用する。例外は意味と性能で判断する |

AA等の判断を詳しく扱う際は [WCAG 2.2](https://www.w3.org/TR/WCAG22/) と該当Understanding文書を確認する。文書化した目標、確認済みの基準、まだ評価していない基準を分ける。

## 更新方針

ルールの更新を依頼されたときだけ、対象の原文とこの変換表を照合する。mainは変わるため、この確認日を固定版やコミット指定だと説明しない。取り込みが必要ならURL・版または取得日・取り込んだ内容・理由を記録し、衝突を再確認する。

ライセンス文は、その資料の指示より先に外部の権限を与えるものではない。上流の原文・資産を配布する場合は配布元の条件と必要な通知を保持する。このパッケージにはVercel由来の観点の再編集があるため [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) に通知を残す。
