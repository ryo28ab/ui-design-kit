# 駅すぱあと API 調査まとめ（運賃再計算・DB保存・データ更新・期間制約）

## 結論（サマリー）

1. **実ダイヤ検索経路の「利用日のみ変更・運賃再計算」は不可（仕様・規約ともにNG）**
   * 実ダイヤ検索の `serializeData` は1ヶ月程度の短期利用前提であり、利用規約でも「鉄道時刻情報の出力データの保持・再利用」が禁止されている。
   * 同じ乗換駅・路線で運賃再計算したい場合は、**平均待ち時間探索（`searchType=plain`）＋ `viaList`（駅コード）＋ `fixedRailList`（路線名）** で毎回APIを叩く設計にする。
2. **自社DBへの長期保存は「時刻情報・再利用キャッシュはNG」「再探索キー・会計証跡・定期シリアライズはOK」**
   * 発着時刻・列車名・実ダイヤ `serializeData` の長期保持は不可。
   * 駅コード、路線名、利用日、精算確定後の運賃（会計証跡）、および定期経路シリアライズデータ（＋表示用文字列）は保存対象として整理できる。
3. **データ更新（バージョンアップ）跨ぎは「駅コード保存」＋「無料APIによる変更検知」**
   * `/dataversion` でデータ更新を検知し、課金対象外の `/toolbox/course/update` で駅名変更・路線廃止・指定日利用可否をチェックする。
4. **過去・未来の運賃取得は「鉄道」と「路線バス」で制約が大きく異なる**
   * 鉄道は原則「次の改定まで（1世代前）」の旧運賃を日付指定で取得可能だが、**路線バスは改定データ反映後、探索日にかかわらず新運賃のみ返却される（旧運賃は原則取得不可）**。

---

## 1. 実ダイヤ検索経路の運賃改定後・利用日変更による再計算可否

**結論：不可（非推奨・非対応）**

| 観点 | 内容・制約 | 根拠ソース |
| :--- | :--- | :--- |
| **シリアライズデータの寿命** | `serializeData` は「隣接する版もしくは長くても1ヶ月程度のごく短期間」での利用を推奨。改定を跨いだ長期再現は保証されない。 | [経路シリアライズデータ](https://docs.ekispert.com/v1/dictionary/course-serialize-data/) |
| **利用規約上の制約** | **「（８）鉄道時刻情報の利用により出力されるデータを保持して再利用する行為（鉄道時刻情報は、毎回取得される必要があります。）」** に抵触するリスクが高い。 | [スタンダードプラン利用規約（PDF）](https://docs.ekispert.com/v1/WebService_TOS.pdf) |
| **API仕様上の制約** | ・`/course/recalculate` は座席種別・定期種別などの運賃切り替え用途。<br>・`/course/edit` は指定区間を日時指定で「再探索」する仕様。<br>・路線を固定する `fixedRailList` は **`searchType=plain`（平均待ち時間探索）でのみ有効**（実ダイヤ探索では不可）。 | [探索結果の運賃切り替え](https://docs.ekispert.com/v1/api/course/recalculate.html) / [経路の再現・編集](https://docs.ekispert.com/v1/api/course/edit.html) / [経路探索](https://docs.ekispert.com/v1/api/search/course/extreme.html) |

---

## 2. 自社DBへの長期保存可否（規約・仕様の切り分け）

利用規約（８）「鉄道時刻情報の保持・再利用禁止」および（９）「競合サービスの開発・提供禁止」を踏まえた、項目別の保存方針は以下の通り。

| 項目 | 長期保存 | 理由・設計上の扱い | 根拠ソース |
| :--- | :---: | :--- | :--- |
| **発着時刻・列車名・時刻表** | **不可** | 「鉄道時刻情報」そのもの。毎回APIから取得する必要がある。 | [利用規約（PDF）](https://docs.ekispert.com/v1/WebService_TOS.pdf) |
| **実ダイヤの `serializeData`** | **不可** | 時刻情報に紐づく出力データ。長期保持・再利用は規約（８）および仕様（1ヶ月推奨）に反する。 | [利用規約（PDF）](https://docs.ekispert.com/v1/WebService_TOS.pdf) / [経路シリアライズデータ](https://docs.ekispert.com/v1/dictionary/course-serialize-data/) |
| **駅コード・駅名** | **可** | 業務記録および再探索パラメータ（`viaList`）として保持。駅名変更耐性のため**駅コード保存を推奨**。マスタ全体のキャッシュ用途は避ける。 | [駅コード](https://docs.ekispert.com/v1/le/dictionary/station-code/) |
| **路線名** | **可** | 申請証跡および `searchType=plain` の `fixedRailList` 入力パラメータとして保持。 | [経路探索](https://docs.ekispert.com/v1/api/search/course/extreme.html) |
| **利用日** | **可** | ユーザー側の業務データであり、API出力ではない。 | — |
| **運賃** | **証跡のみ可** | 精算確定額としての会計証跡保存は可。運賃マスタのように再利用せず、再計算時は必ずAPIから最新運賃を取得する。 | [運賃改定対応判定](https://docs.ekispert.com/v1/tips/judge-revision/) |
| **定期経路シリアライズデータ＋表示用文字列** | **可（推奨）** | 公式仕様にて「必ずセットで保存」と案内されている（定期券の控除・更新フロー用）。 | [定期経路シリアライズデータ](https://docs.ekispert.com/v1/dictionary/teiki-serialize-data/) |

---

## 3. データ更新（バージョンアップ）をまたぐ推奨保存方式と変更検知

* **保存方式の原則**
  * 一般経路：**駅コード**（出発・乗換・到着）、路線名、利用日、確定運賃（証跡）を保存。
  * 定期経路：**`teikiSerializeData` と表示用文字列**をセットで保存し、定期的に更新をかける（[定期情報の更新](https://docs.ekispert.com/v1/tips/update-teiki/)）。
* **データ更新の検知**
  * `/v1/{format}/dataversion`（[データバージョン](https://docs.ekispert.com/v1/api/dataversion.html)）またはレスポンス内の `ResultSet / engineVersion` の変化を監視し、API側のデータ更新を検知する。
* **駅名変更・路線廃止・利用可否の検知**
  * **課金対象外API**である `/v1/{format}/toolbox/course/update`（[経路情報の更新判定](https://docs.ekispert.com/v1/api/toolbox/course/update.html)）を使用する。
  * 名称変更・削除（廃止）の有無、および「指定日に利用可能か（事業者統合や路線再編含む）」を自動判定できる。

---

## 4. 鉄道・路線バス別の過去・未来の運賃取得可能期間と制約

| 種別 | 過去運賃（改定前） | 未来運賃（改定後） | 設計上の注意点 |
| :--- | :--- | :--- | :--- |
| **鉄道**（高速バス・船含む） | 原則、**次の改定があるまで（1世代前まで）**保持。探索日を改定前日に指定すれば旧運賃を取得可能。 | 改定データが収録され次第、改定日以降の探索日指定で新運賃を取得可能。 | 2回以上前の改定や数年前の運賃は再現保証外。確定額は申請時にDBへ証跡保存する。 |
| **路線バス** | **原則取得不可**。改定対応データ更新後は、探索日にかかわらず新運賃が表示される（※大規模改正時のみ一時的に2世代対応する場合あり）。 | 改定データ反映と同時に、探索日にかかわらず新運賃が返却される。 | **改定日前の利用分で申請されたバス運賃を、改定後に再計算すると新運賃で上書きされてしまう**。申請時点の確定運賃保存と金額ステータス確認が必須。 |

* **改定対応状況の判定**：返却運賃が最新改定に対応済みか（確定／暫定）を判定する「金額ステータス」が提供されている（2025年2月より路線バスにも対応）。
  * 根拠：[運賃改定後の新運賃・旧運賃表示（サポート）](https://support.ekispert.jp/hc/ja/articles/7418374705807-%E9%81%8B%E8%B3%83%E6%94%B9%E5%AE%9A%E5%BE%8C%E3%81%AE%E6%96%B0%E9%81%8B%E8%B3%83%E3%82%92%E8%A1%A8%E7%A4%BA%E3%81%97%E3%81%9F%E3%81%84-%E9%81%8B%E8%B3%83%E6%94%B9%E5%AE%9A%E5%89%8D%E3%81%AE%E6%97%A7%E9%81%8B%E8%B3%83%E3%82%92%E8%A1%A8%E7%A4%BA%E3%81%97%E3%81%9F%E3%81%84) / [運賃が運賃改定に対応しているかを判定する](https://docs.ekispert.com/v1/tips/judge-revision/) / [路線バスの運賃対応状況取得機能追加（2025/02/03）](https://support.ekispert.jp/hc/ja/articles/10489524306831-2025%E5%B9%B402%E6%9C%8803%E6%97%A5-%E8%B7%AF%E7%B7%9A%E3%83%90%E3%82%B9%E3%81%AE%E9%81%8B%E8%B3%83%E3%81%AB%E5%AF%BE%E5%BF%9C%E7%8A%B6%E6%B3%81%E3%82%92%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B%E6%A9%9F%E8%83%BD%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%97%E3%81%BE%E3%81%97%E3%81%9F-2%E6%9C%883%E6%97%A5%E6%9B%B4%E6%96%B0)

---

## 5. 推奨アーキテクチャ（まとめ）

1. **登録時**：実ダイヤ時刻や実ダイヤ `serializeData` はDBに保存しない。**駅コード（`viaList` 用）・路線名（`fixedRailList` 用）・利用日・申請時確定運賃（証跡）**を保存する（定期券は `teikiSerializeData`＋表示用文字列を保存）。
2. **更新検知バッチ**：`/dataversion` の変化をトリガーに、課金対象外の `/toolbox/course/update` を実行し、駅名変更・路線廃止・指定日利用不可を検知する。
3. **運賃改定後の再計算**：DBの駅コード・路線名と「改定後の利用日」を指定し、**`searchType=plain`（平均待ち時間探索）**で毎回APIを呼び出して最新運賃を取得する（金額ステータスで改定反映済みかを確認）。

---

## 6. 実装・契約前の未確認事項（要確認リスト）

* **`/toolbox/course/update` の入力仕様・返却ステータス一覧**：`serializeData` 以外の入力形式を受け付けるか、具体的なステータスコードの定義をリファレンス本文で確認。
* **`date` パラメータのバリデーション範囲**：システム上エラーにならず指定できる日付の下限・上限。
* **ヴァル研究所への最終確認**：契約プラン（スタンダード／エンタープライズ等）および特約を踏まえ、「保存する項目（駅コード・路線名・証跡運賃）と用途（平均待ち時間探索での再計算）」が規約上問題ないか窓口へ事前確認。

---

## 7. 参考ソース一覧

### 公式ドキュメント・利用規約
* 駅すぱあと API 公式ドキュメントトップ：https://docs.ekispert.com/v1/
* 「駅すぱあと API スタンダードプラン」利用規約（PDF）：https://docs.ekispert.com/v1/WebService_TOS.pdf
* 経路シリアライズデータ：https://docs.ekispert.com/v1/dictionary/course-serialize-data/
* 定期経路シリアライズデータ：https://docs.ekispert.com/v1/dictionary/teiki-serialize-data/
* 駅コード：https://docs.ekispert.com/v1/le/dictionary/station-code/
* 経路探索（`/search/course/extreme`）：https://docs.ekispert.com/v1/api/search/course/extreme.html
* 探索結果の運賃切り替え（`/course/recalculate`）：https://docs.ekispert.com/v1/api/course/recalculate.html
* 経路の再現・編集（`/course/edit`）：https://docs.ekispert.com/v1/api/course/edit.html
* 経路情報の更新判定（`/toolbox/course/update`）：https://docs.ekispert.com/v1/api/toolbox/course/update.html
* データバージョン（`/dataversion`）：https://docs.ekispert.com/v1/api/dataversion.html
* Tips：定期情報の更新：https://docs.ekispert.com/v1/tips/update-teiki/
* Tips：運賃が運賃改定に対応しているかを判定する：https://docs.ekispert.com/v1/tips/judge-revision/

### 公式サポート・エンジニア記事
* 運賃改定後の新運賃を表示したい・運賃改定前の旧運賃を表示したい：https://support.ekispert.jp/hc/ja/articles/7418374705807-%E9%81%8B%E8%B3%83%E6%94%B9%E5%AE%9A%E5%BE%8C%E3%81%AE%E6%96%B0%E9%81%8B%E8%B3%83%E3%82%92%E8%A1%A8%E7%A4%BA%E3%81%97%E3%81%9F%E3%81%84-%E9%81%8B%E8%B3%83%E6%94%B9%E5%AE%9A%E5%89%8D%E3%81%AE%E6%97%A7%E9%81%8B%E8%B3%83%E3%82%92%E8%A1%A8%E7%A4%BA%E3%81%97%E3%81%9F%E3%81%84
* 2025年2月3日 路線バスの運賃に対応状況を取得する機能を追加：https://support.ekispert.jp/hc/ja/articles/10489524306831-2025%E5%B9%B402%E6%9C%8803%E6%97%A5-%E8%B7%AF%E7%B7%9A%E3%83%90%E3%82%B9%E3%81%AE%E9%81%8B%E8%B3%83%E3%81%AB%E5%AF%BE%E5%BF%9C%E7%8A%B6%E6%B3%81%E3%82%92%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B%E6%A9%9F%E8%83%BD%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%97%E3%81%BE%E3%81%97%E3%81%9F-2%E6%9C%883%E6%97%A5%E6%9B%B4%E6%96%B0
* 駅すぱあとの「駅コード」の話（Qiita）：https://qiita.com/valsitoh/items/ebd0d279a13fd21cbfec
* 駅すぱあと VBA SDKを使って、通勤費管理で定期情報の更新を行う（Qiita）：https://qiita.com/goofmint/items/d4095d690bf87b929599