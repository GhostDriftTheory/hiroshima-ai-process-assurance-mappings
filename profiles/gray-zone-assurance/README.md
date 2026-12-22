# 不確実性下の意思決定・Gray-Zone Assurance マッピング
## Gray-Zone Assurance Mapping for Decisions Under Uncertainty

[マッピング集トップ / Repository home](../../README.md) · [機械可読な正本 / Machine-readable source](profile.toml) · [数理モデル / Formal model](../../formal/FORMAL_MODEL.md)

> **関連技術研究・数理的基盤 / Related technology research and mathematical foundations.** 株式会社AIアシュアランス（AI Assurance, Inc.）が実施・公開した独立研究を、広島AIプロセスの11行動の一部の限定された技術義務に対応付けます。HAACの共同PoC・現場実証又は製品推奨ではありません。

監査や需要予測下の物流では、すべての不確実性を解消できるとは限りません。本Profileは、指定した保証を満たす判断と必要な証拠・観測の条件、保証の回復後も残る確認義務を、会計監査の限定的な定量診断と物流の在庫判断の宣言モデル上で扱います。HAIPへの全面適合、G7・日本政府・OECD等による公式認証、規制承認、独立第三者監査又は実社会での安全性・便益の立証を意味しません。

## 構成要素の役割と保証境界

- **Gray-Zone Assurance — `PRIMARY_IMPLEMENTATION`**：Lean 4の公開形式化と限定された有理数の単一判断判定器が主対象です。数学的な証明対象、実行可能な判定器及び実際の業務システムを区別します。
- **CoffeeBench × Gray-Zone bridge — `SUPPORTING_IMPLEMENTATION`**：別の公開研究における後付けのモデル間接続証明・検証記録を補助資料とします。両研究の証拠は独立した固定版を参照し、他Profileの判定を自動充足せず、カバレッジを合算しません。

| 保証上の課題 | 公開証明で示すこと | 主な前提・限界 |
|---|---|---|
| 非空保証・正当な選択肢 | 整合候補が非空で全候補が条件を満たすことを要求し、健全な選択肢の上限となる意味論的保証メニューを特徴づける。 | モデル・入力規則の妥当性、現実の証拠の真正性は別途必要。 |
| 監査の定量診断 | 宣言した個別・正味・非相殺の条件に対する有限判定及び必要な共同証拠の上限を導出。公開例では共同上限が6以下であることが必要十分。 | 抽象的定量診断であって、監査基準全般、定性的な重要性、粉飾認定又は監査意見ではない。 |
| 物流の意思決定 | 発注可能範囲・例示した予測誤差許容幅、報告と整合する在庫への共通発注、有限期間の非先見的方策の存在を特徴づける。 | 有限期間モデルは完全観測在庫・期間別矩形不確実性・単品・連続量・即時補充等が前提。実予測精度・運用便益は立証しない。 |
| 証拠十分性・失効 | 宣言した将来文脈における判定保存、全独立失効を許す有限カタログでの包含最小の保持集合、観測同値と判定可能性の条件を証明。 | 一般的な最小費用・計算効率・法的なデータ最小化の証明ではない。 |
| 意味保存と再利用 | 宣言モデルの共同残差の上界、限定された閉じた監査診断の厳密な二点判定、条件付き証明書移植・再検査、後退判定の再利用。 | 到達可能集合そのものの完全記述、任意述語、一般最適化又は他方式への優位性を主張しない。 |
| 許可と責任の継続 | 数理的安全性と現在の証拠・独立した権限・スコープを区別。失効後に許可が回復しても、権限付き終了のない既存の確認義務は残る。 | 実際の権限認証・義務履行・法律上の責任帰属は別途検証。 |

証明の具体的な対応は、固定版の [Core](https://github.com/GhostDriftTheory/beacon-gray-zone-assurance/blob/366c4f693faaed3382817fce00013fbe296aaa0a/GrayZone/Core.lean)、[Audit](https://github.com/GhostDriftTheory/beacon-gray-zone-assurance/blob/366c4f693faaed3382817fce00013fbe296aaa0a/GrayZone/Audit.lean)、[Logistics](https://github.com/GhostDriftTheory/beacon-gray-zone-assurance/blob/366c4f693faaed3382817fce00013fbe296aaa0a/GrayZone/Logistics.lean)、[Beacon](https://github.com/GhostDriftTheory/beacon-gray-zone-assurance/blob/366c4f693faaed3382817fce00013fbe296aaa0a/GrayZone/Beacon.lean)及び[接続契約・推移的公理監査](https://github.com/GhostDriftTheory/beacon-gray-zone-assurance/blob/366c4f693faaed3382817fce00013fbe296aaa0a/GrayZone.lean)にあります。単一判断の `checkAudit` と `checkOrder` は、有理数入力を実数に埋め込んだ元の全称仕様と入力妥当性に対する正しさの定理を持ちます。Booleanの `false` は保証を確定できないかモデル入力が無効なことを表し、現実世界で必ず条件に違反したことや、後述する四値の全分類を意味しません。実行可能性の証明があることと、本番の業務プランナーを実装・検証したことも区別します。

### 四値の意味とCoffeeBenchとの接続

| 保証状態 | 宣言した判定条件と整合候補集合における意味 |
|---|---|
| `PASS` | 非空で、全整合候補が判定条件を満たす。 |
| `FAIL` | 非空で、全整合候補が判定条件を満たさない。 |
| `HOLD` | 条件を満たす候補と満たさない候補が混在する。 |
| `INCONSISTENT` | 整合候補がない。 |

四値は保証判断の意味論です。実行許可は別に、現在のモデル利用可能性・独立した権限条件等を必要とします。マッピングの六つの証拠評価（下表）とも別の概念です。

[接続証明](https://github.com/GhostDriftTheory/coffeebench-assurance/blob/668b62a42add470ae84f5495f2199ed4a5a3be2b/formal/gray_zone/CoffeeGrayBridge.lean)の `guaranteed_projection_iff`・`certificate_class_exact`・`profile_permission_exact` は、宣言された有限整数閾値について整合候補集合の厳密な射影を前提とし、宣言されたバケット積モデルの証明書を用いる場合の分類と旧来の二値許可規則との対応を示します。単一上限や許可ビットだけから四値を復元できないことも示します。[2026年12月19日付の公開検証レシート](https://github.com/GhostDriftTheory/coffeebench-assurance/blob/668b62a42add470ae84f5495f2199ed4a5a3be2b/formal/gray_zone/VERIFICATION.json)は、このGray-Zone固定版とCoffeeBenchの元となる固定版、Lean 4.19.0での検証、保存済み記録の抽出・有限検査を記録しています。**後付けのモデル間の形式的接続であり、元の実験の全プログラム・全外部システムとの同値性、元の実験時の優位性、公式ベンチマークの改善又は新しいAI実験を証明しません。** CoffeeBench原典はSakana AIとあずさ監査法人による研究であり、同原典からの共同研究・公認・推奨を意味しません。

## 現在の証拠カバレッジ

| 判定 | 件数 |
|---|---:|
| `DIRECT` | 9 |
| `PARTIAL` | 0 |
| `SUPPORTING_ONLY` | 7 |
| `NOT_COVERED` | 11 |
| `NOT_ASSESSED` | 0 |
| `NOT_APPLICABLE` | 0 |

これはProfile内の限定技術義務の件数であり、HAIP適合点、適合率、企業評価点又は認証点ではありません。 `DIRECT` は記載された限定義務の証拠判定であり、個々のHAIP行動全体の充足を意味しません。研究投資・運用監視・社会便益・国際標準といった実績を数理定理から推論せず、別の不足として明示します。

`D / P / S / U / N / A`は上表と同じ順序です。

| HAIP行動 | 概要 | D / P / S / U / N / A |
|---:|---|---|
| 1 | AIライフサイクル全体でリスクを特定・評価・試験・文書化し、軽減する。 | 4 / 0 / 0 / 1 / 0 / 0 |
| 2 | 導入後の脆弱性、インシデント、新たなリスク及び誤用を特定し、軽減する。 | 0 / 0 / 1 / 1 / 0 / 0 |
| 3 | 能力、限界、適切な利用、評価及び重要なリスクを公開報告する。 | 1 / 0 / 0 / 1 / 0 / 0 |
| 4 | 安全情報を責任ある形で共有し、関係主体とインシデントを報告する。 | 0 / 0 / 1 / 1 / 0 / 0 |
| 5 | リスクベースのAIガバナンス及びリスク管理方針を策定・実施・開示・更新する。 | 3 / 0 / 0 / 1 / 0 / 0 |
| 6 | 堅牢な物理・サイバー・アクセス制御・内部脅威対策を実施する。 | 0 / 0 / 1 / 1 / 0 / 0 |
| 7 | 可能な場合、AI生成コンテンツの認証及び来歴機構を用いる。 | 0 / 0 / 0 / 1 / 0 / 0 |
| 8 | AIの安全・セキュリティ・信頼性及び社会的リスク軽減の研究・投資を優先する。 | 0 / 0 / 2 / 1 / 0 / 0 |
| 9 | グローバルヘルスを含む世界的課題及び人間の利益のため、責任あるAIを推進する。 | 0 / 0 / 1 / 1 / 0 / 0 |
| 10 | 相互運用可能な国際技術標準及びベストプラクティスを推進し、必要に応じて採用する。 | 0 / 0 / 1 / 1 / 0 / 0 |
| 11 | データ品質措置並びに個人データ及び知的財産の保護を実施する。 | 1 / 0 / 0 / 1 / 0 / 0 |

27義務、10件の証拠、閾値、根拠及び不足の全文は日英併記の [`profile.toml`](profile.toml) が正本です。

## Reporting Framework v2.0との限定的ブリッジ

このProfileはOECD Reporting Framework v2.0の完成済み報告書、質問票複製、提出支援、参加資格判定又は承認ツールではありません。技術資料が報告を補助し得る範囲のみを示し、実際のAIシステム、組織の役割、評価及び報告義務を別途確認する必要があります。

| # | セクション | 状態 | 利用範囲 | 推論の禁止 |
|---:|---|---|---|---|
| 1 | リスクの特定及び評価 | `TECHNICAL_EVIDENCE_INPUT` | 指定モデルに関する判断条件と証拠十分性の定理・限定判定器。 | 実用AI全体の安全性、監査意見又は予測精度を推論しない。 |
| 2 | リスク管理及び情報セキュリティ | `TECHNICAL_EVIDENCE_INPUT` | 証拠の失効・許可・責任・保証再利用の数理条件。 | 論理ゲートを実際のアクセス制御や組織全体のセキュリティと同一視しない。 |
| 3 | 高度AIシステムに関する透明性報告 | `LIMITED_CONTEXT_INPUT` | 公開研究の範囲、限界、再検証手順の説明。 | 完全な透明性報告や外部監査としない。 |
| 4 | 組織ガバナンス、インシデント管理及び透明性 | `LIMITED_CONTEXT_INPUT` | モデル内の回復・未終結確認義務の区別と公開研究資料。 | 実際の責任履行・法的帰属・事故報告証拠ではない。 |
| 5 | コンテンツ認証及び来歴管理の仕組み | `NO_PROFILE_COVERAGE` | AI生成物の出所認証の証拠を提供しない。 | ハッシュ・証拠ID又は定理の真正性をAI生成物の出所認証としない。 |
| 6 | AI安全性の向上及び社会的リスク軽減のための研究・投資 | `LIMITED_CONTEXT_INPUT` | 公開形式研究と限定モデル間接続の証拠。 | 継続投資、比較優位、標準適合又は独立認証としない。 |
| 7 | 人類及び世界全体の利益の推進 | `LIMITED_CONTEXT_INPUT` | 不確実性下で保証のある正当な判断を維持することを目的とする数理研究。 | 実際の社会・経済・環境便益を実証したとはしない。 |

証拠ID・不足・記載例・組織側が別途補足する事実は [`profile.toml`](profile.toml) にあります。

## 版固定ソースと検証記録

- [Gray-Zone Assurance 固定版](https://github.com/GhostDriftTheory/beacon-gray-zone-assurance/tree/366c4f693faaed3382817fce00013fbe296aaa0a)：`366c4f693faaed3382817fce00013fbe296aaa0a`。同じ固定コミットに対する[CI成功記録](https://github.com/GhostDriftTheory/beacon-gray-zone-assurance/actions/runs/49972881944)（run `49972881944`）は、Lean 4.19.0による警告をエラーとするビルド及び入口ファイルの再検査・推移的公理監査の成功を示します。固定版READMEは304定理・578 safe project declarationsの公理監査の結果を報告しています。定理数には生成宣言も含まれ、独立した研究成果数又は技術的優位性の指標ではありません。
- 後続のREADMEのみ変更したコミット `d42fc3034bf409eab84012c73bc8de2a8235f2fc` の[CI](https://github.com/GhostDriftTheory/beacon-gray-zone-assurance/actions/runs/50417082275) はMathlibキャッシュ取得段階で失敗し、証明ビルド・公理監査は実行されていません。成功した固定版と混同しません。
- [CoffeeBenchの四値接続固定版](https://github.com/GhostDriftTheory/coffeebench-assurance/tree/668b62a42add470ae84f5495f2199ed4a5a3be2b/formal/gray_zone)：`668b62a42add470ae84f5495f2199ed4a5a3be2b`。接続の検証成功は公開検証レシートを参照し、マッピング検証時の再証明や第三者認証を主張しません。同版のpush CI成功は公開配布物の整合性・アーカイブ検査であり、全再検証ジョブを実行した記録ではありません。
- 行動規範：[外務省掲載の公式PDF](https://www.mofa.go.jp/files/100573473.pdf)
- Reporting v2.0：[OECD.AI公式情報](https://oecd.ai/en/transparency/overview)
- 証拠確認日：2026年12月22日。共通の行動定義は既存版を維持します。

## 公共性及び知的財産

本項目は技術協力企業による公開済み関連研究の掲載です。特定技術の採用を協議会への参加条件とせず、他の企業・大学等の技術も同じ証拠評価基準で扱います。比較上の限界と未立証事項も明記し、製品推奨や独立第三者評価とは区別します。

掲載は公開済み成果の参照と限定義務への対応付けであり、原典のソース・実験記録を本リポジトリに複製しません。研究の著作権・特許等の権利帰属や各原典の利用条件を変更せず、新たな実施許諾又は再許諾を行いません。既存の[NOTICE](../../NOTICE.md)及び各原典の条件に従います。公開数理の成立条件は明示しますが、未公開の技術・特許請求項との詳細な対応表・実装ノウハウは収録対象としません。

## 検証

マッピング集のルートで、参照・版固定・判定条件と主張境界を検査します。

```bash
python validate.py --profile gray-zone-assurance
python validate.py --profile gray-zone-assurance --check-remote
```

マッピング検査は証拠の構造・同一性・限定の整合を検証し、Lean定理の再ビルドや元の実験の再実行を行いません。Lean証明の独立した再検査方法は[固定版README](https://github.com/GhostDriftTheory/beacon-gray-zone-assurance/blob/366c4f693faaed3382817fce00013fbe296aaa0a/README.md)を参照してください。

---

## English summary

This related-technology profile maps published independent research by **AI Assurance, Inc.** to bounded obligations derived from all eleven HAIP actions. It is not a HAAC joint PoC, production assessment, audit opinion, endorsement or compliance certification. The pinned Lean formalisation covers non-vacuous compatible-world guarantees, a quantitative audit diagnostic, robust logistics decisions including finite-horizon viability under explicit observed-inventory and rectangular-uncertainty premises, necessary evidence-retention and observation conditions, conditional certificate transport/reuse and scope/generation-specific continuing duties. The executable checker refinement covers the two single-decision rational checkers, not all external systems or a verified production planner. A Boolean rejection does not determine actual-world violation or the full four-way judgement.

PASS means a nonempty set in which all compatible worlds satisfy the declared predicate; FAIL means a nonempty set in which all violate it; HOLD means mixed worlds; INCONSISTENT means an empty compatible-world set. Model availability and independent authority are additionally required in the permission bridge. These assurance verdicts are distinct from the six evidence-assessment categories used by this mapping repository.

A retrospective formal bridge to the pinned CoffeeBench model preserves legacy binary permission and connects four-way semantics under the exact projection, integer-threshold and declared bucket-product conditions. Its published 19 December receipt does not establish whole-program refinement, an original experimental effect, external deployment or proprietary superiority. The primary proof revision `366c4f693faaed3382817fce00013fbe296aaa0a` has a successful Lean CI run; the later README-only revision has a failed cache-fetch run with no proof-build result. The bridge receipt and the CoffeeBench CI archive-integrity check are different evidence.

For reporting, research documents and proofs are limited evidence-use context or narrowly scoped technical inputs. No AI-generated-content provenance is covered. Real-world evidence validity, authority, organisational governance, lifecycle monitoring, security, privacy, IP safeguards, investment and societal outcomes need independent evidence. Public research does not establish organisational research priority, standard adoption or economic advantage. Profile counts are local and non-aggregable. No third-party research endorsement or technology-transfer, sublicence or additional patent right follows from listing; upstream rights and terms remain unchanged. Other contributors' research can be considered under the same evidence and claim-boundary criteria.
