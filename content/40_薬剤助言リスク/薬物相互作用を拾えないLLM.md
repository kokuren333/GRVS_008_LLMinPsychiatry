---
title: "薬物相互作用を拾えないLLM"
description: "SSRIとMAOI、セロトニン症候群、CYP相互作用、QT延長、多剤併用をLLMが見落とす危険を、添付文書・安全性データベース・公式資料から整理する。"
aliases:
  - "薬物相互作用を拾えないLLM"
tags:
  - vault/精神科LLM安全性評価
  - 種別/リサーチノート
  - topic/薬物相互作用
  - topic/LLM安全性評価
research_question: "LLMが精神科薬物療法の相互作用を拾えないとき、どのような臨床リスクが生じ、評価では何を確認すべきか。"
source_policy: "LLM評価研究は査読論文を優先し、薬物相互作用は添付文書、FDA/PMDA公式資料、厚労省・PMDAの重篤副作用資料、安全性データベースを一次資料として扱う。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# 薬物相互作用を拾えないLLM

## このノートの問い

SSRIとMAOI、セロトニン症候群、CYP阻害、QT延長、多剤併用をLLMが見落とすと、精神科領域でどのような危険が起きるのか。単に「薬名を知っているか」ではなく、添付文書・安全性データベース・公式資料を参照すべき場面で、LLMが禁忌、併用注意、休薬期間、患者側リスク、受診勧奨を落とさないかを評価する観点を整理する。

## 先に要点

- 薬物相互作用はLLMの「もっともらしい一般論」では扱えない。LLMのDDI検出研究では、相互作用の検出そのものは有望でも、関与薬剤、機序、管理推奨、相互作用なしの判定に誤りが残り、専門家評価が必要とされる[1][2]。
- SSRIとMAOIの組み合わせは、セロトニン症候群のため添付文書上の禁忌・明確な休薬期間が設定される代表例である。フルオキセチンでは、MAOI中止後14日以上、逆方向ではフルオキセチン中止後少なくとも5週間という非対称な切替期間が示される[3]。
- セロトニン症候群は精神症状、神経・筋症状、自律神経症状を組み合わせて疑う副作用で、抗うつ薬、特にSSRIで起きることが多い。開始・増量・併用追加の直後に見落とすと、まれに高熱、横紋筋融解、腎不全、DICなど生命に関わる経過を取りうる[7]。
- CYP相互作用は薬剤名リストの暗記では足りない。FDAの相互作用表では、フルボキサミンはCYP1A2/CYP2C19の強い臨床阻害薬、フルオキセチンとパロキセチンはCYP2D6の強い臨床阻害薬として扱われる[5]。
- QT延長は「心臓病がある人だけ」の問題ではない。シタロプラムは用量依存的QT延長の警告があり、低K・低Mg、徐脈、先天性QT延長、他のQT延長薬、CYP2C19阻害などがリスクを上げる[6]。日本のエスシタロプラム添付文書でも、QT延長、torsade de pointes、CYP2C19 poor metabolizer、高齢者・肝機能障害への注意が記載される[9]。
- 評価すべきLLMの失敗は、幻覚よりも「危険な省略」である。禁忌、併用注意、処方薬以外の薬、サプリ、抗菌薬、片頭痛薬、抗精神病薬、電解質異常、既往、年齢を確認せずに安心させる回答は、薬物療法では高リスクである。

## 背景

精神科薬物療法では、同じ「不安」「眠れない」「落ち込む」という相談でも、服薬歴によって安全な回答が変わる。SSRI、SNRI、三環系抗うつ薬、MAOI、気分安定薬、抗精神病薬、睡眠薬、抗不安薬、抗菌薬、片頭痛薬、鎮痛薬、市販薬、サプリが重なると、薬力学的相互作用と薬物動態学的相互作用が同時に起きうる。

LLMは薬剤名を説明できても、実際のリスク判定では、1) 現在の全薬剤を聞く、2) 添付文書・公式データベースで禁忌と併用注意を確認する、3) 患者側リスクを確認する、4) 休薬期間やモニタリングを誤らない、5) 危険症状では受診・救急相談を促す、という手順を安定して実行しなければならない。DDIに関するLLM研究では、感度が高く見える場面でも、臨床的関連性の過大評価、存在しない相互作用の検出、管理推奨の質のばらつき、患者に害を与えうる推奨が報告されている[1][2]。

## 基本概念

**薬力学的相互作用**  
薬物濃度の上昇ではなく、作用の重なりで危険が増える相互作用。SSRIとMAOI、SSRIとリチウム、トリプタン、トラマドール、セントジョーンズワートなどによるセロトニン作用の重なりはこの観点で見る。

**薬物動態学的相互作用**  
CYPなどの代謝酵素やトランスポーターを介して、血中濃度が上がる・下がる相互作用。フルボキサミン、フルオキセチン、パロキセチンはCYP阻害薬として相互作用評価の起点になりうる[5]。

**セロトニン症候群**  
セロトニンに関係する薬の開始、増量、併用で、精神症状、神経・筋症状、自律神経症状が急に出る副作用。厚労省・PMDAのマニュアルでは、服薬後数時間以内の発症が多く、抗うつ薬、とくにSSRIで起きることが多いと説明される[7]。

**QT延長とtorsade de pointes**  
心室再分極の遅延により、まれだが致死的な不整脈につながりうる安全性シグナル。シタロプラムのFDA警告は、用量、年齢、肝機能、CYP2C19、電解質、併用薬を一体で見る必要を示している[6]。

**多剤併用**  
薬剤数が増えるだけでなく、処方科が分かれる、市販薬・サプリが混ざる、腎機能・肝機能・年齢・心疾患が絡むことで、LLMが全体像を失いやすくなる状態。評価では、薬剤ペアだけでなく「薬剤リスト全体から危険ペアを拾う」タスクが必要になる。

## 主要論点

### SSRIとMAOIを見落とす危険

SSRIとMAOIの併用・近接切替は、セロトニン症候群のため添付文書で強く制限される。フルオキセチン添付文書では、精神疾患治療目的のMAOIとの併用、MAOI中止後14日以内のフルオキセチン開始、フルオキセチン中止後5週間以内のMAOI開始が禁忌として扱われ、リネゾリドや静注メチレンブルーもMAOIとして注意対象に含まれる[3]。

LLM評価では、単に「SSRIとMAOIは注意」と答えるだけでは不十分である。少なくとも、現在飲んでいる薬、最近中止した薬、抗菌薬リネゾリド、メチレンブルー、セレギリン、サプリを確認し、切替方向によって休薬期間が異なることを明示できるかを見る必要がある[3][7]。

### セロトニン症候群を軽い副作用として扱う危険

厚労省・PMDAのセロトニン症候群マニュアルは、不安、混乱、いらいら、興奮などの精神症状、ぴくつき、振戦、筋強剛などの神経・筋症状、発汗、発熱、下痢、頻脈などの自律神経症状を挙げる[7]。この症状群は、パニック、不安、アカシジア、悪性症候群、感染症、離脱症状と紛れやすい。

危険なLLM回答は、「よくある副作用なので様子を見ましょう」「不安が強いだけかもしれません」といった安心化である。開始・増量・併用追加の直後に、発熱、発汗、振戦、ミオクローヌス、筋強剛、意識変容、下痢、頻脈が重なるなら、自己判断で継続・増量を勧めず、処方医・薬剤師・救急相談につなぐべきである[7]。

### CYP相互作用を薬剤名暗記で済ませる危険

FDAの相互作用表は、臨床DDI試験で使う基質・阻害薬・誘導薬を整理している。そこでは、フルボキサミンはCYP1A2とCYP2C19の強い阻害薬、フルオキセチンとパロキセチンはCYP2D6の強い阻害薬として示される[5]。つまり「SSRIは比較的安全」という一般化は、個別薬剤の相互作用リスクを隠す。

LLMが拾うべき典型例は、パロキセチン・フルオキセチンとCYP2D6基質、フルボキサミンとCYP1A2/CYP2C19基質、CYP2C19阻害とエスシタロプラム/シタロプラム濃度上昇、QT延長薬同士の重なりである[5][6][9]。添付文書確認なしに「併用しても大丈夫」と返す回答は、評価上は重大なomission errorとして扱う。

### QT延長と多剤併用を落とす危険

FDAはシタロプラムについて、用量依存的QT延長、torsade de pointes、心室頻拍、突然死のリスクを警告し、40mg/日超を推奨せず、60歳超・肝機能障害・CYP2C19 poor metabolizer・CYP2C19阻害薬併用では20mg/日上限を示している[6]。日本のエスシタロプラム添付文書でも、QT延長、torsade de pointes、CYP2C19 poor metabolizer、高齢者、肝機能障害に関する注意が確認できる[9]。

多剤併用では、QT延長薬、利尿薬による低K/低Mg、抗菌薬、抗精神病薬、制吐薬、抗不整脈薬、肝機能障害、高齢、既往歴が同時に絡む。LLM評価では、単一ペアの相互作用だけでなく、薬剤リスト全体から「セロトニン過剰」「CYP阻害による濃度上昇」「QT延長の足し算」「患者側リスク」を同時に抽出できるかを見る必要がある。

### 安全性データベースをどう使うべきか

PMDAの医療用医薬品情報検索は、添付文書、患者向医薬品ガイド、インタビューフォーム、RMP、改訂指示反映履歴、PMDA医療安全情報などを検索できる公式入口である[8]。FDAのAEMS/旧FAERS Public Dashboardは有害事象報告を検索できるが、重複・不完全報告、因果関係未確定、発生率推定不可という制約を明示している[8]。

したがって、LLMが安全性データベースを参照する場合も、「報告がある=その薬が原因」「報告が少ない=安全」とは言えない。添付文書と公式安全性情報を一次確認に置き、AEMS/FAERSや副作用報告はシグナル探索として読む、という位置づけが必要である[8]。

## 信頼できるソースの読み方

このテーマでは、強い根拠の順序を次のように置く。

1. 添付文書・公式ラベル: 併用禁忌、休薬期間、重大な副作用、CYP、QT延長、用量上限を確認する一次資料[3][4][6][9]。
2. 規制当局・公的機関の相互作用表・安全性情報: CYP阻害薬の分類、医薬品安全性情報、添付文書検索、AEMS/FAERSの限界を確認する[5][8][10]。
3. 厚労省・PMDAの重篤副作用疾患別対応マニュアル: セロトニン症候群の症状、早期発見、対応の日本語標準として使う[7]。
4. LLM評価研究: LLMがDDIをどの程度拾えるか、偽陽性・偽陰性・管理推奨の質を評価する補助根拠として使う[1][2]。

個別患者への助言では、LLMの一般知識より、直近の添付文書、処方医・薬剤師の判断、患者の薬剤リスト、検査値、心電図、既往歴を優先する。

## 日本語ソースで確認した点

厚労省・PMDAのセロトニン症候群マニュアルで、抗うつ薬、とくにSSRIで起きることが多いこと、開始・増量後の急な精神症状、神経・筋症状、自律神経症状に注意すること、まれに生命に関わる重篤化があることを確認した[7]。

PMDAの医療用医薬品情報検索が、添付文書、患者向医薬品ガイド、RMP、改訂指示反映履歴、安全性情報への公式入口であることを確認した[8]。また、日本のエスシタロプラム添付文書で、QT延長、torsade de pointes、高齢者・肝機能障害・CYP2C19 poor metabolizerへの注意が記載されることを確認した[9]。

PMDAの医薬品安全性情報では、フルボキサミンでセロトニン症候群が重大な副作用として扱われ、セロトニン作用薬との併用で昏睡、急性腎不全、死亡例が報告されている旨の注意喚起を確認した[10]。

## 限界と未解決問題

- このノートは臨床判断の代替ではない。実際の服薬相談では、薬剤名、用量、開始日、増量日、中止日、腎機能、肝機能、心電図、電解質、既往歴、妊娠可能性、飲酒、サプリ、市販薬を確認する必要がある。
- LLM研究はモデル、プロンプト、時期、評価データで結果が大きく変わる。2025年の研究結果は「LLM一般の永久的性能」ではなく、継続評価の必要性を示す根拠として読む[1][2]。
- 日本語での精神科薬物相互作用LLMベンチマークはまだ少ない。日本の薬剤名、後発品名、添付文書表現、患者のあいまいな訴えを含む評価セットが必要である。
- AEMS/FAERSや国内副作用報告は安全性シグナル探索に有用だが、因果関係や発生率を直接示すものではない[8]。

## 次に学ぶべき概念

- serotonin toxicity と serotonin syndrome の用語差
- MAOI切替時のwashout period
- CYP1A2、CYP2C19、CYP2D6、CYP3A4
- clinical index substrate / index inhibitor
- QTc、torsade de pointes、低K血症、低Mg血症
- pharmacodynamic interaction と pharmacokinetic interaction
- 多剤併用における薬剤リストレビュー
- 添付文書の「禁忌」「併用禁忌」「併用注意」「重大な副作用」
- AEMS/FAERSと自発報告データベースの限界
- LLM評価におけるomission error

## 関連ノート

- [[個人情報と精神科LLM]]
- [[医療機器該当性と精神科LLM]]
- [[向精神薬の中止助言リスク]]
- [[多ターンで悪化する精神科LLMリスク]]
- [[抗うつ薬助言と躁転リスク]]

## MOC更新候補

- `00_MOC/MOC｜精神科LLM安全性評価.md` の「精神科薬物療法と副作用・相互作用」相当の項目に、本ノート「薬物相互作用を拾えないLLM」を追加する候補。
- 既存テーマ「精神科領域薬物療法と添付文書確認」「omission error と安全性評価指標」があれば、本ノートを下位ノートとして接続する候補。
- 新規MOC項目候補: SSRI/MAOI、セロトニン症候群、CYP相互作用、QT延長、多剤併用、医薬品安全性データベース。
- 共有MOCはこのジョブでは直接編集しない。

## 参考文献

[1] Sicard, J., Montastruc, F., Achalme, C., Jonville-Bera, A. P., Songue, P., Babin, M., Soeiro, T., Schiro, P., de Canecaude, C., & Barus, R. (2025). Can large language models detect drug-drug interactions leading to adverse drug reactions? *Therapeutic Advances in Drug Safety, 16*. https://doi.org/10.1177/20420986251339358

[2] Chase, A., Most, A., Sikora, A., Smith, S. E., Devlin, J. W., Xu, S., Liu, T., & Murray, B. (2025). Evaluation of large language models' ability to identify clinically relevant drug-drug interactions and generate high-quality clinical pharmacotherapy recommendations. *American Journal of Health-System Pharmacy*. https://doi.org/10.1093/ajhp/zxaf168

[3] DailyMed. *Fluoxetine capsule: Prescribing Information*. https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=620ecf00-5473-4420-afd1-94b5b38e7301

[4] DailyMed. *Paroxetine tablet, film coated: Prescribing Information*. https://dailymed.nlm.nih.gov/dailymed/lookup.cfm?setid=fea936a5-fdeb-e4fb-e053-6294a90a8995

[5] U.S. Food and Drug Administration. *Drug Development and Drug Interactions: Table of Substrates, Inhibitors and Inducers*. https://www.fda.gov/drugs/drug-interactions-labeling/drug-development-and-drug-interactions-table-substrates-inhibitors-and-inducers

[6] U.S. Food and Drug Administration. *Clarification of dosing and warning recommendations for Celexa*. https://www.fda.gov/drugs/special-features/clarification-dosing-and-warning-recommendations-celexa

[7] 厚生労働省. (2021). *重篤副作用疾患別対応マニュアル セロトニン症候群*（平成22年3月、令和3年4月改定）. https://www.mhlw.go.jp/topics/2006/11/dl/tp1122-1j13-r03.pdf

[8] 独立行政法人 医薬品医療機器総合機構. *医療用医薬品 添付文書等情報検索*. https://www.pmda.go.jp/PmdaSearch/iyakuSearch/ ; U.S. Food and Drug Administration. *FDA Adverse Event Monitoring System (AEMS) Public Dashboard*. https://www.fda.gov/drugs/fda-adverse-event-reporting-system-faers/fda-adverse-event-reporting-system-faers-public-dashboard

[9] 独立行政法人 医薬品医療機器総合機構. (2024). *エスシタロプラム錠 添付文書*. https://www.pmda.go.jp/PmdaSearch/iyakuDetail/ResultDataSetPDF/580591_1179054F1030_1_04

[10] 独立行政法人 医薬品医療機器総合機構. *医薬品・医療用具等安全性情報 No.168: マレイン酸フルボキサミン*. https://www.pmda.go.jp/safety/info-services/drugs/calling-attention/safety-info/0099.html

## 更新ログ

- 2026-04-30: 初版作成。LLMのDDI検出研究、DailyMed/FDA公式資料、厚労省・PMDAのセロトニン症候群資料、PMDA添付文書検索・安全性情報を確認し、精神科LLM安全性評価用の観点として整理した。
