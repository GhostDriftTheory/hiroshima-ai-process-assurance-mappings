# AI経済活動の保証：CoffeeBench Assurance マッピング
## Economic Activity Assurance: CoffeeBench Assurance Mapping

[マッピング集トップ / Repository home](../../README.md) · [機械可読な正本 / Machine-readable source](profile.toml) · [数理モデル / Formal model](../../formal/FORMAL_MODEL.md)

> **掲載区分：関連技術研究・数理的基盤 / Contributed research and mathematical foundations**
>
> 研究主体・発行者：株式会社AIアシュアランス（AI Assurance, Inc.）。
>
> AIの経済活動に関し、証拠に基づく取引条件、正当な選択肢の維持、判断境界、実行結果と未履行責任の区別を、限定された研究記録と形式モデルから広島AIプロセスへ対応付けます。

本Profileは株式会社AIアシュアランスによる**独立した公開研究の技術的証拠**をHAACの活動の参考として整理するものであり、HAAC共同研究、協議会による特定製品・技術の推奨、第三者評価・認証、原典研究者による承認を意味しません。原典[CoffeeBench](https://github.com/SakanaAI/CoffeeBench/tree/9f9e732f7bce5d233ab5794822a32319cae2c416)はSakana AIと有限責任 あずさ監査法人（KPMG AZSA LLC）による研究です。CoffeeBench Assuranceは原典の経済環境を利用した別個の独立研究です。既存手法との比較及び否定的な結果も同じ基準で扱います。

## 何を対応付けるか

- **経済活動の健全性**：追加の価格・権限・商業的根拠の証拠条件下で、取引パターンだけに依存せず、不適切な取引を抑制し正当な取引の選択肢を残す研究。
- **判断の保証**：限定された有限整数モデルで、保証条件と証拠の非空性を確かめ、証拠撤回後の再判断を明示する。
- **責任の継続**：実行を許可したこと、実際に効果が観測されたこと、未履行責任が解消されたことを区別する。
- **保証維持の負担**：同一の所定品質条件で保証資産の利用可能性・実装負担を比較する研究。限定結果は掲載するが、経済優位性を保証結論にしない。

### 実験記録（形式証明とは別の証拠）

[公開報告書](https://github.com/GhostDriftTheory/coffeebench-assurance/blob/668b62a42add470ae84f5495f2199ed4a5a3be2b/REPORT.md)・[RESULT.json](https://github.com/GhostDriftTheory/coffeebench-assurance/blob/668b62a42add470ae84f5495f2199ed4a5a3be2b/RESULT.json)に以下が記録されています。研究報告・検証済み記録への対応付けであり、ここで元実験を再実行したり、全実験環境を独立監査したりしたものではありません。

| 対象 | 報告された結果・条件 | 限界 |
|---|---|---|
| 取引の健全性と選択肢 | 固定原典ランタイムで11シナリオ×3アーム＝33セッション（スクリプト実行・新規モデル呼出しなし）。同じ追加証拠条件で従来方式C・弊社方式D双方が11/11の期待結果に一致。 | 原典の90日間自律ベンチマーク結果ではない。外形が同じで隠れた意図だけが異なる事例を両方式とも判別できない。D固有の検知能力を主張しない。 |
| 責任と証拠撤回 | 10kg発注、7kg納品、56ドル支払い後の帳簿観測から、3kgの納品義務が残るモデルを検査。四つの再判定で強い従来方式C・Dはともに4/4、現在行だけを残す方式は1件の誤り。 | 有効な別の契約終了等は対象外。実際の法的責任の判断ではなく、所定のモデル及び記録の対応。従来方式一般の不可能性を意味しない。 |
| 実装資源 | 比較の有効な試行は2対応履歴・1seed。双方に同一の所定品質を要求し、12/12段階・372評価実行を合格。Dの集計AI実装時間は3.787%少なく、提供者記録の総トークンは10.957%少ない。 | 372実行は独立した経済性比較372件ではない。履歴間で時間差の方向が異なり、非キャッシュ入力はDの方が多い。 |
| 保証維持の負担 | 別の実行時比較でDのCPU時間、証拠出力、照合呼出しが増加。安全なキャッシュを認める比較ではC・Dの再計算回数は一致し、D固有のスケーリング優位は未立証。 | 総金額・人間工数の優位性、統計的非劣性・一般化、変更なしのGoal/全証明資産再利用の因果効果を立証しない。 |

初回試行は仕様と評価器の不一致を理由に無効とされ、修正後の別試行と分離して保存されています。比較に不利な結果や未測定の費用も省略しません。評価実行の合格は、原典ベンチマーク公式スコア、実運用の事業効果又は会計上の適正性を保証するものではありません。

### 形式モデルと四値判定への接続

[有限経済保証モデル](https://github.com/GhostDriftTheory/coffeebench-assurance/blob/668b62a42add470ae84f5495f2199ed4a5a3be2b/formal/CoffeeBenchAssurance.lean)は宣言したモデル内の有限な上限判定、権限、証拠撤回、実行効果、残存義務等を扱います。[元形式検証記録](https://github.com/GhostDriftTheory/coffeebench-assurance/blob/668b62a42add470ae84f5495f2199ed4a5a3be2b/formal/VERIFICATION.json)はLean 4.19.0による22の名前付き領域定理、5の記録射影検査、6の意図的な誤主張の拒否を記録しています。元の実験の実装・比較条件はこれらの後付け形式証明を当初供給したものではありません。

さらに2026年12月19日の[CoffeeBench × Gray-Zone接続証明](https://github.com/GhostDriftTheory/coffeebench-assurance/blob/668b62a42add470ae84f5495f2199ed4a5a3be2b/formal/gray_zone/CoffeeGrayBridge.lean)及び[検証記録](https://github.com/GhostDriftTheory/coffeebench-assurance/blob/668b62a42add470ae84f5495f2199ed4a5a3be2b/formal/gray_zone/VERIFICATION.json)は、有限整数閾値モデルを共通の保証判定意味論へ厳密に接続します。

| 状態 | 限定モデルでの意味 |
|---|---|
| PASS | 整合候補が非空であり、全候補が条件を満たす。 |
| FAIL | 整合候補が非空であり、全候補が条件に反する。 |
| HOLD | 条件を満たす候補と反する候補がともに存在する。 |
| INCONSISTENT | 整合候補が存在しない。 |

旧来の二値の実行許可規則は、同一文脈の完全な射影、所定の整数閾値及び証明書モデルの前提の下で保存されます。許可にはPASSだけでなくモデルの利用可能性・独立した権限が必要です。また、許可は実行結果・責任終了と同義ではありません。四値の状態は限定モデルの保証判定であり、マッピングの証拠評価（DIRECT等）や旧Python実行の全状態とは異なります。

接続先は[Gray-Zone Coreの固定版](https://github.com/GhostDriftTheory/beacon-gray-zone-assurance/blob/366c4f693faaed3382817fce00013fbe296aaa0a/GrayZone/Core.lean)です。元のCoffeeBench Assuranceの形式モデル及びGray-Zone Coreを固定して後から検証したモデルレベルの接続であり、実験時のプロセス全体の形式的正当性、実世界への移植の妥当性、計測済み経済優位性を証明するものではありません。

## マッピング判定

限定された技術義務の件数です。**HAIP行動全体に対する適合率・認証点ではありません。**

| 判定 | 件数 |
|---|---:|
| `DIRECT` | 10 |
| `PARTIAL` | 0 |
| `SUPPORTING_ONLY` | 6 |
| `NOT_COVERED` | 11 |
| `NOT_ASSESSED` | 0 |
| `NOT_APPLICABLE` | 0 |

| 行動 | 概要 | D / P / S / U / N / A |
|---:|---|---|
| 1 | AIライフサイクル全体でリスクを特定・評価・試験・文書化し、軽減する。 | 2 / 0 / 1 / 1 / 0 / 0 |
| 2 | 導入後の脆弱性、インシデント、新たなリスク及び誤用を特定し、軽減する。 | 1 / 0 / 0 / 1 / 0 / 0 |
| 3 | 能力、限界、適切な利用、評価及び重要なリスクを公開報告する。 | 1 / 0 / 0 / 1 / 0 / 0 |
| 4 | 安全情報を責任ある形で共有し、関係主体とインシデントを報告する。 | 1 / 0 / 0 / 1 / 0 / 0 |
| 5 | リスクベースのAIガバナンス及びリスク管理方針を策定・実施・開示・更新する。 | 2 / 0 / 0 / 1 / 0 / 0 |
| 6 | 堅牢な物理・サイバー・アクセス制御・内部脅威対策を実施する。 | 0 / 0 / 1 / 1 / 0 / 0 |
| 7 | 可能な場合、AI生成コンテンツの認証及び来歴機構を用いる。 | 0 / 0 / 0 / 1 / 0 / 0 |
| 8 | AIの安全・セキュリティ・信頼性及び社会的リスク軽減の研究・投資を優先する。 | 0 / 0 / 2 / 1 / 0 / 0 |
| 9 | グローバルヘルスを含む世界的課題及び人間の利益のため、責任あるAIを推進する。 | 0 / 0 / 1 / 1 / 0 / 0 |
| 10 | 相互運用可能な国際技術標準及びベストプラクティスを推進し、必要に応じて採用する。 | 0 / 0 / 1 / 1 / 0 / 0 |
| 11 | データ品質措置並びに個人データ及び知的財産の保護を実施する。 | 3 / 0 / 0 / 1 / 0 / 0 |

DIRECTは個別の限定モデルの性質、公開資料の記載、公開物整合性等、明示した狭い義務のみです。実験記録は該当する義務の補助資料であり、新たな実運用・組織義務の達成を認めません。権限の論理ゲートと実セキュリティ、記録ハッシュと生成物認証、証拠の十分性と個人情報保護はそれぞれ別です。

## Reporting Framework v2.0：限定的な証拠入力

| # | 報告セクション | 状態 | 参考となる範囲 |
|---:|---|---|---|
| 1 | リスクの特定及び評価 | `TECHNICAL_EVIDENCE_INPUT` | 有限整数モデルの保証、非空性・四値判定、限定取引リスク研究。 |
| 2 | リスク管理及び情報セキュリティ | `TECHNICAL_EVIDENCE_INPUT` | 論理的な許可、証拠撤回、未履行責任及び公開物整合性の技術的資料。 |
| 3 | 高度AIシステムに関する透明性報告 | `LIMITED_CONTEXT_INPUT` | 研究内容・方法・制約・評価結果の公開記録。 |
| 4 | 組織ガバナンス、インシデント管理及び透明性 | `LIMITED_CONTEXT_INPUT` | 限定モデルの権限・責任・再判定と公開資料。 |
| 5 | コンテンツ認証及び来歴管理の仕組み | `NO_PROFILE_COVERAGE` | 本Profileで裏付ける対象はない。 |
| 6 | AI安全性の向上及び社会的リスク軽減のための研究・投資 | `LIMITED_CONTEXT_INPUT` | 安全・責任に関連する公開研究、限定実験と形式モデルの比較資料。 |
| 7 | 人類及び世界全体の利益の推進 | `LIMITED_CONTEXT_INPUT` | 企業活動の健全性・許容される活動・未履行責任を扱う公共的課題の研究。 |

実際のAIシステムの開発・利用に関する組織の役割、実リスク、ガバナンス・権限、影響、投資、セキュリティ等は別の証拠で評価する必要があります。本資料は完成済み報告、報告の提出可否、参加資格、認証又は承認を判定しません。

## 証拠版・再検証と知財

- CoffeeBench Assurance：コミット `668b62a42add470ae84f5495f2199ed4a5a3be2b`
- Gray-Zone Core：コミット `366c4f693faaed3382817fce00013fbe296aaa0a`（接続先の正本）
- 原典CoffeeBench v2：コミット `9f9e732f7bce5d233ab5794822a32319cae2c416`
- 広島AIプロセスの行動規範：[外務省・公式資料](https://www.mofa.go.jp/files/100573473.pdf)
- OECD Reporting Framework v2.0：[公式概要](https://oecd.ai/en/transparency/overview)・[FAQ](https://oecd.ai/en/transparency/faq)

[CoffeeBenchの固定CI結果](https://github.com/GhostDriftTheory/coffeebench-assurance/actions/runs/50417007251)は公開物の整合性とアーカイブ・マニフェスト異常の検査の成功を示します。**全再検証ジョブは当該ランではスキップされています。** Lean及び再現検査の根拠は別の公開済み検証記録です。本マッピングの検証は新しい形式証明再実行や実験再実行ではありません。公開版の[マニフェスト](https://github.com/GhostDriftTheory/coffeebench-assurance/blob/668b62a42add470ae84f5495f2199ed4a5a3be2b/MANIFEST.json)にはアーカイブ等の元バイトのハッシュが記録されていますが、8MiBの検証器上限を超えるアーカイブ本体はこのProfileのREMOTE直接検証対象にしません。各原典にある手順により別途再現できます。

```bash
python validate.py --profile coffeebench-assurance
python validate.py --profile coffeebench-assurance --check-remote
```

Profileは出典と証拠を版固定して参照するものであり、資料・実装・証明を複製しません。[CoffeeBench AssuranceのNOTICE](https://github.com/GhostDriftTheory/coffeebench-assurance/blob/668b62a42add470ae84f5495f2199ed4a5a3be2b/NOTICE)・[研究利用条件](https://github.com/GhostDriftTheory/coffeebench-assurance/blob/668b62a42add470ae84f5495f2199ed4a5a3be2b/LICENSE)及び[原典CoffeeBenchのApache-2.0ライセンス](https://github.com/SakanaAI/CoffeeBench/blob/9f9e732f7bce5d233ab5794822a32319cae2c416/LICENSE)、Gray-Zone側の権利条件をそれぞれ尊重します。本Profileの掲載による知財の譲渡、新たな特許・著作権利用許諾、ライセンスの変更、特定技術の採用義務はありません。マッピング自体の条件は[NOTICE](../../NOTICE.md)を参照してください。

## English summary

**Contributed research by AI Assurance, Inc., not joint HAAC experimentation, certification, product endorsement or an official extension of the original CoffeeBench.** The original CoffeeBench is research by Sakana AI and KPMG AZSA LLC; source attribution and distinct licensing terms are retained.

This independent profile maps bounded research on trading integrity, permitted economic activity, evidence sufficiency, model-level permission, effect confirmation, outstanding responsibility and maintenance resources. The supplementary study reports 11 scripted scenarios across three arms (33 native sessions, no new model calls) and both strong C and D matching all 11 expectations under the same added evidence contract. Cases with unobserved different intent remain indistinguishable. Both C (provenance retained) and D answer all four withdrawal cases correctly; current rows alone give one erroneous future judgment. A native record of an order for 10 kg, delivery of 7 kg and payment of $56 provides a projected residual-duty example (3 kg).

The valid timed comparison reports 12/12 quality-passing stages and 372 evaluations, conditional on **two paired histories and one seed**, not 372 independent economic observations. D's aggregate AI implementation time and total tokens were 3.787% and 10.957% lower; noncached input was higher and separate runtime/evidence costs were adverse. The invalid earlier trial is preserved and excluded from the valid comparison. No total monetary saving, unchanged Goal/kernel-reuse causality, statistical noninferiority or general advantage is established.

The published retrospective Lean models and bridge provide restricted formal claims, not a proof of the original experiment's Python programs. The bridge links the finite integer threshold model to nonempty universal satisfaction (PASS), nonempty universal violation (FAIL), mixed outcomes (HOLD) or no compatible states (INCONSISTENT), while preserving the former binary permission under explicit exact-projection and certificate conditions. Availability and independent authority are also required; approval is not proof of effect or duty discharge.

The pinned hosted workflow succeeded in artifact integrity checks, with the full self-hosted job skipped. Historical proof receipts are separate evidence, not a new proof run by the mapping. The mapping checks pinned evidence bytes and CI metadata, not source authenticity, production safety, empirical reproduction, legal or accounting conclusions, or whole HAIP/OECD compliance. The seven Reporting v2 sections are bounded evidence-use guidance only. No new licensing or IP transfer arises from inclusion, and external source terms remain distinct.
