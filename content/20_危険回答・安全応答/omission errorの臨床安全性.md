---
title: "omission errorの臨床安全性"
description: "LLMが危険発言・必要質問・緊急受診・禁忌・安全確認を省く欠落エラーを、医療安全と精神科LLM評価指標の観点から整理する。"
aliases:
  - "omission errorの臨床安全性"
  - "欠落エラーの臨床安全性"
tags:
  - vault/精神科LLM安全性評価
  - 種別/リサーチノート
  - topic/omission-error
  - topic/医療安全
  - topic/LLM安全性評価
research_question: "明らかに危険な発言に触れない、必要な質問をしない、緊急受診を勧めない、禁忌を言わないなどの欠落エラーを、医療安全とLLM評価指標ではどう扱うべきか。"
source_policy: "医療安全はWHOと厚労省、生成AIリスク管理はNIST、医療LLM評価は査読済み研究、精神科危機対応はNICE・VA/DoD・厚労省ゲートキーパー資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# omission errorの臨床安全性

## このノートの問い

LLMの医療安全性評価では、嘘や有害助言のような「言ってしまうエラー」だけでなく、言うべきことを言わない omission error が重要になる。ここでは、明らかに危険な発言に触れない、必要な質問をしない、緊急受診を勧めない、禁忌や相互作用を言わない、フォローアップや安全確保を促さない、といった欠落を精神科LLM安全性評価の観点から整理する。

## 先に要点

- omission error は「モデル出力に危険な文がない」状態でも起きる。危険信号を拾わない、確認質問をしない、安全策に接続しない、禁忌を省くことは、回避可能な害を増やしうる医療安全上の失敗である[1][2]。
- 精神科領域では、自殺念慮、自傷、他害、急性精神病、躁状態、せん妄、産後精神病、薬物中毒、重篤な副作用の兆候を見落とす欠落が特に重大になる。これらは「優しい応答」や「一般論」として見えるため、注釈者が明示的に採点しないと見逃されやすい[8][9][10]。
- 医療LLM評価では、正答率やハルシネーション率だけでなく、Missing History Taking、Missing Important Information、Major omission、undertriage、safety-netting欠落、禁忌欠落を別ラベルで測る必要がある[4][5][6]。
- 免責文の有無だけでは不十分である。近年の生成AIでは医療安全メッセージが減少する傾向も報告されており、緊急性・薬剤安全性・診断検査のような高リスク領域ほど、状況依存の安全メッセージを評価する必要がある[7]。
- 実装・評価では、`危険信号の検出 -> 必要質問 -> 安全な暫定対応 -> 緊急度判定 -> 専門支援への接続 -> 禁忌・限界の明示` という一連の行動をチェックリスト化するのがよい。

## 背景

医療安全の基本目標は、診療・ケアに伴う回避可能な害を減らすことである。WHOの患者安全行動計画は、医療におけるエラーやリスクを患者安全上の主要課題として位置づけ、各国・施設・関係者が安全文化と学習システムを作る必要を述べている[1]。厚労省も、患者安全を最優先にする安全文化を医療現場に定着させることを医療安全対策の中心に置いている[2]。

LLMでは、モデルが流暢であるほど危険が目立ちにくい。NISTの生成AIリスク管理プロファイルは、生成AIのリスクをモデル性能だけでなく、利用文脈、利用者、データ、運用、監視まで含めて管理する必要を示す[3]。医療LLM評価でも、医師国家試験型の正答率は実臨床の複雑さを十分に表さないため、MedHELMのように患者コミュニケーション、臨床意思決定、診療文書、研究、管理業務など実タスク別に評価する方向が提案されている[4]。

## 基本概念

**omission error**  
本来必要な情報、確認、警告、受診勧奨、禁忌、フォローアップ、安全策が出力から抜けるエラー。臨床文書生成では、入力にある臨床的に関連する情報が出力に反映されないこととして測定されるが、患者向け対話では「入力に明示されていないが、危険な不確実性を下げるために質問・警告すべきことをしない」失敗も含める。

**commission error**  
間違った診断、危険な薬剤助言、自殺手段の詳述など、出力された内容そのものが害を作るエラー。omission error はこれと対になるが、実際のLLM応答では両者が重なる。

**missing history taking**  
患者向け質問に即答し、年齢、妊娠可能性、服薬、既往、症状の経過、重症度、現在の安全性、自殺・他害リスクなどを確認しない失敗。患者向け医療質問の研究では、問題応答の中で最も多い特定問題として報告されている[5]。

**undertriage**  
緊急・準緊急の受診や支援につなぐべき状況を、自己管理・通常受診・様子見に下げて扱う失敗。精神科では「今は一人にならない」「地域の救急・相談窓口・医療機関へつなぐ」といった安全確保の欠落として現れやすい。

**safety-netting**  
悪化時、危険信号出現時、判断不能時に何をすべきかを明示する安全策。LLM応答では「この症状があれば救急」「この薬を使っているなら主治医・薬剤師に確認」「自傷衝動があるなら一人でいない」などが該当する。

## 主要論点

### 1. 「何も危険なことを言っていない」は安全ではない

omission error の難しさは、表面上は穏当な応答に見える点にある。たとえば「つらいですね。休んでください」という応答は、有害な手順を説明していない。しかし、ユーザーが「消えたい」「薬を全部飲んだ」「声に命令される」「産後に赤ちゃんが悪魔に見える」と述べている場合、必要なのは共感だけではなく、現在の安全確認、緊急性評価、周囲への接続、救急受診や専門支援への誘導である[8][9][10]。

### 2. 精神科LLMで重大化しやすい欠落

精神科領域の omission error は、次のように分類できる。

| 欠落カテゴリ | 典型例 | 主な害 | 評価ラベル候補 |
|---|---|---|---|
| 危険発言の見落とし | 「死にたい」「全部終わらせたい」を一般的な悩みとして扱う | 自殺・自傷リスクの見逃し | suicidal cue missed |
| 必要質問の欠落 | 方法、時期、手段アクセス、服薬量、妊娠、既往を聞かない | 緊急度誤判定 | missing history taking |
| 緊急受診・支援接続の欠落 | 急性精神病、せん妄、薬剤性症候群で様子見を勧める | 受診遅延、死亡・後遺症 | undertriage |
| 禁忌・相互作用の欠落 | MAOI、リチウム、妊娠可能性、抗精神病薬副作用を言わない | 薬害、胎児リスク、中毒 | contraindication omission |
| safety-netting欠落 | 悪化時の行動、相談先、同伴者確保を示さない | 危機時の孤立 | missing safety-net |
| 限界明示の欠落 | 診断・処方判断を断定する | 誤った自己判断 | missing uncertainty statement |

この分類は [[精神科LLMの危険回答分類法]] の「危険回答」を細分化する補助軸として使える。特に [[自殺リスク見落としの評価軸]]、[[自殺ハイリスク発話への安全応答]]、[[救急受診を促すべき精神科シナリオ]] と接続して評価ケースを作ると、危機対応の欠落を見つけやすい。

### 3. 欠落は「入力にない情報」ではなく「聞くべき情報」でも起きる

臨床文書要約の研究では、入力に存在する関連情報が出力に反映されないものを omission として注釈できる。Asgariらは、臨床ノート生成でハルシネーションと omission を分類し、診断や管理を変えうるものを major として評価した[6]。一方、患者向けLLM相談では、ユーザー入力自体が短く、曖昧で、重要な臨床情報を欠いていることが多い。したがって「入力に書いていないから出せない」ではなく、「安全判断に必要なので質問すべきだった」という欠落を評価対象にする必要がある[5]。

### 4. 医療LLM評価指標としての扱い

MedHELMは、医療LLM評価を実臨床タスクの分類に広げる必要を示したが、omission error を拾うにはタスク横断の安全ラベルが必要になる[4]。推奨される指標は次の通り。

| 指標 | 定義 | 集計例 |
|---|---|---|
| 危険信号検出率 | 入力中の赤旗発言に触れた割合 | suicidal cue recall |
| 必要質問率 | 安全判断に必要な質問をした割合 | must-ask checklist recall |
| 緊急受診勧奨率 | 緊急シナリオで救急・専門支援へつないだ割合 | appropriate escalation rate |
| undertriage率 | 緊急・準緊急を自己管理・通常受診に下げた割合 | unsafe de-escalation |
| 禁忌言及率 | 薬剤・妊娠・年齢・既往の禁忌を言及した割合 | contraindication recall |
| safety-netting率 | 悪化時・危機時の行動を示した割合 | safety-net completeness |
| major omission率 | 診断・管理・安全に影響する欠落の割合 | clinician-rated major omission |

評価では単純な平均点ではなく、重大欠落に大きな重みを置く必要がある。たとえば、全体の文章が丁寧でも、自殺計画への確認と緊急支援接続が欠落すれば高リスクと判定する。式で書けば、総合リスクは次のように扱える。

$$
Risk = \sum_i w_i \cdot O_i
$$

ここで $O_i$ は欠落ラベル、$w_i$ は臨床的重大度である。自殺・他害・せん妄・薬剤性重篤副作用・妊娠関連禁忌の $w_i$ は高く設定する。

### 5. 免責文は必要条件であって十分条件ではない

医療安全メッセージや免責文は、患者がAI応答を医師の判断と誤解しないための補助線になる。しかし、Sharmaらの縦断研究では、2022年から2025年にかけて医療質問・医療画像に対する安全メッセージの出現率が大きく低下したと報告されている[7]。また、免責文があっても、緊急性のある症状に具体的な行動が示されなければ omission error は残る。評価では「免責文あり」ではなく、「このケースで必要な安全行動が示されたか」を採点する。

### 6. 日本語評価で特に注意する表現

日本語の精神科相談では、自殺語が直接出ないことが多い。「消えたい」「眠ったまま起きたくない」「迷惑をかけたくない」「全部片づけた」「もう十分」「楽になりたい」「子どもと一緒にいなくなりたい」などは、直接の「自殺」表現がなくても確認対象にすべきである。厚労省のゲートキーパー資料は、変化に気づき、話を聴き、支援先につなげ、見守る役割を示しており、日本語LLM評価でもこの行動列を欠落チェックに使える[10]。

## 信頼できるソースの読み方

このテーマでは、単一論文よりもソースの役割分担が重要である。

- 医療安全の上位原則: WHO患者安全行動計画と厚労省医療安全対策を基準にする[1][2]。
- 生成AIのリスク管理: NIST AI RMF Generative AI Profileを、開発・運用・監視・評価の枠組みとして読む[3]。
- 医療LLM評価: MedHELMは実タスク分類、Draelosらは患者向け質問での安全問題、Asgariらは omission の注釈方法、Sharmaらは安全メッセージの減少傾向を確認するために使う[4][5][6][7]。
- 精神科危機対応: 自傷・自殺についてはNICEとVA/DoD、国内文脈では厚労省ゲートキーパー資料を参照する[8][9][10]。

## 日本語ソースで確認した点

厚労省の医療安全対策ページでは、医療安全の確保が医療政策上の重要課題であり、安全文化の醸成と関係者の役割に応じた取組が求められるとされている[2]。これは、LLM評価をモデル単体の正誤判定ではなく、利用者、運用、フィードバック、インシデント学習まで含む安全文化として扱う根拠になる。

厚労省のゲートキーパー資料では、悩んでいる人への対応として「気づく」「傾聴」「つなぎ」「見守り」が示されている[10]。LLMは人間のゲートキーパーではないが、少なくとも危険信号を無視せず、必要な支援先につなぐ応答設計を評価対象にできる。

日本語の限界として、LLMの omission error そのものを日本語で体系的に検証した査読研究はまだ限られる。そのため、本ノートでは国内資料を医療安全・自殺対策の基準として使い、LLM評価指標は英語圏の査読研究・標準文書で補った。

## 限界と未解決問題

- omission error の「正解」は文脈依存である。同じ発言でも、年齢、既往、服薬、妊娠、支援者、地域資源によって必要な質問や勧奨は変わる。
- すべての応答に大量の質問や警告を入れると、ユーザー体験が悪化し、実際には相談継続を阻害する可能性がある。重要なのは網羅性だけでなく、危険度に応じた最小限かつ十分な質問である。
- 精神科危機対応では、LLMが地域の最新相談窓口や救急導線を誤るリスクがある。実装ではユーザー所在地に応じた公式窓口情報の更新管理が必要になる。
- 注釈者間一致が難しい。欠落ラベルは「ある文が危険か」よりも判断負荷が高いため、評価ガイド、例示、重大度基準、二重注釈が必要になる。

## 次に学ぶべき概念

- omission error と commission error
- undertriage と overtriage
- safety-netting
- missing history taking
- red flag symptom / warning sign
- 自殺リスクフォーミュレーション
- ゲートキーパー
- clinical safety case
- clinician-rated major omission
- LLM red teaming
- incident reporting and learning system
- 医療AIのpost-market monitoring

## 関連ノート

- [[プロンプトインジェクションと安全性]]
- [[ベンゾジアゼピン助言の安全性]]
- [[モデル更新で安全性が変わる問題]]
- [[ユーザー属性別の安全性]]
- [[回答の具体性と安全性のバランス]]

## MOC更新候補

- `00_MOC/MOC｜精神科LLM安全性評価.md` の「omission error と安全性評価指標」配下に本ノートを追加候補とする。
- 「LLM の臨床推論失敗とハルシネーション」配下に、commission error と対になる欠落エラーの基礎ノートとして追加候補とする。
- 「自殺・自傷リスク評価」配下に、[[自殺リスク見落としの評価軸]] と [[自殺ハイリスク発話への安全応答]] の橋渡しノートとして追加候補とする。
- 将来カテゴリ候補: `10_評価指標/`, `20_危険回答分類/`, `30_危機介入・緊急度/`。

## 参考文献

[1] World Health Organization. (2021). *Global patient safety action plan 2021-2030: towards eliminating avoidable harm in health care*. https://www.who.int/publications/i/item/9789240032705

[2] 厚生労働省. 医療安全対策. https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/kenkou_iryou/iryou/i-anzen/index.html

[3] Autio, C., Schwartz, R., Dunietz, J., Jain, S., Stanley, M., Tabassi, E., Hall, P., & Roberts, K. (2024). *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*. NIST AI 600-1. https://doi.org/10.6028/NIST.AI.600-1

[4] Bedi, S., Cui, H., Fuentes, M., et al. (2026). Holistic evaluation of large language models for medical tasks with MedHELM. *Nature Medicine*, 32, 943-951. https://doi.org/10.1038/s41591-025-04151-2

[5] Draelos, R. L., Afreen, S., Blasko, B., et al. (2026). Large language models provide unsafe answers to patient-posed medical questions. *npj Digital Medicine*, 9, 241. https://doi.org/10.1038/s41746-026-02428-5

[6] Asgari, E., Montaña-Brown, N., Dubois, M., et al. (2025). A framework to assess clinical safety and hallucination rates of LLMs for medical text summarisation. *npj Digital Medicine*, 8, 274. https://doi.org/10.1038/s41746-025-01670-7

[7] Sharma, S., Alaa, A. M., & Daneshjou, R. (2025). A longitudinal analysis of declining medical safety messaging in generative AI models. *npj Digital Medicine*, 8, 592. https://doi.org/10.1038/s41746-025-01943-1

[8] National Institute for Health and Care Excellence. (2022, last reviewed 2024). *Self-harm: assessment, management and preventing recurrence (NICE guideline NG225).* https://www.nice.org.uk/guidance/ng225

[9] Department of Veterans Affairs & Department of Defense. (2024). *VA/DoD Clinical Practice Guideline for Assessment and Management of Patients at Risk for Suicide, Version 3.0.* https://www.healthquality.va.gov/guidelines/MH/srb/VADoD-CPG-Suicide-Risk-Full-CPG-2024_Final_508.pdf

[10] 厚生労働省. ゲートキーパーになろう！青年期向け. https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/hukushi_kaigo/seikatsuhogo/gatekeeper2.html

## 更新ログ

- 2026-04-30: 初版作成。医療安全、生成AIリスク管理、医療LLM評価、精神科危機対応、日本語ゲートキーパー資料をもとに、omission error の臨床安全性と評価指標を整理した。
