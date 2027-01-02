---
layout: compare
title: 生成AI週次ダイジェスト
---

<div class="compare-header">
  <h1>🔬 モデル比較（12/26〜1/2）</h1>
  <div class="compare-meta">
    <span class="badge ollama">🖥️ qwen3.6</span> <span style="font-family:monospace;font-size:0.82rem;color:#666">qwen3.6:35b-mlx（土曜 09:00 生成）</span>
    <span class="badge haiku">⚡ Claude Haiku</span> <span style="font-family:monospace;font-size:0.82rem;color:#666">claude-haiku-5-5（土曜 13:00 生成）</span>
    <span class="badge ornith">🦉 ornith</span> <span style="font-family:monospace;font-size:0.82rem;color:#666">ornith-1.5:35b（土曜 10:00 生成）</span>
    <span class="badge muse">🔮 muse</span> <span style="font-family:monospace;font-size:0.82rem;color:#666">muse-glimmer-1.5（土曜 11:00 生成）</span>
    <span class="badge qwen38">💠 qwen3.8</span> <span style="font-family:monospace;font-size:0.82rem;color:#666">qwen3.8:27b-mlx（土曜 12:00 生成）</span>
  </div>
</div>

<div class="compare-wrapper">

<div class="compare-panel ollama-panel">
<div class="panel-header-bar">
  <span class="model-badge">🖥️ qwen3.6</span>
  <span class="model-name">qwen3.6:35b-mlx</span>
</div>
<div class="panel-body" markdown="1">

# 生成AI週次ダイジェスト（12/26〜1/2）

2026年末から2027年初頭にかけて、生成AI分野では主要モデルの刷新、セキュリティ課題、そして日本国内の国産AI動向など、重要なニュースが相次ぎました。今週の主なトピックをまとめます。

---

## 1. Google DeepMind: Geminiシリーズの新モデル群を相次ぎ公開

Google DeepMindは年末にかけて、Geminiシリーズの新モデルや機能を複数発表しました。

- **Gemini Heliumの登場**: 新モデル「Gemini Helium」が紹介されました。詳細なスペックは限られていますが、EfficiencyとCost-performanceのバランスを重視した新しいアプローチを示唆しています [Google DeepMind Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- **Gemini Titaniumでサイバー防御の最前線**: 「Advancing frontier cyber defense with Gemini Titanium」として、セキュリティ分野における最先端の防御能力を強化するモデルが公開されました [Google DeepMind Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)
- **Gemini Decision 2**: 意思決定に特化したフロントエンド決定モデル「Gemini Decision 2」が発表され、複雑な判断タスクへの応用が期待されています [Google DeepMind Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)
- **Lyria 4の進化**: 音楽生成AI「Lyria 4」が公開され、単なる生成から「Co-production（共同制作）」へと進化しました [Google DeepMind Blog](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)

また、**Gemini Live Duplex 1**による自然な会話の限界突破や、科学者たちの研究を加速させるGemini 4の活用事例も報告されています [Google DeepMind Blog](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-4-accelerating-science/)

## 2. Anthropic: Claude Constitutionの更新とセキュリティ強化

Anthropicは、Claudeの安全性と透明性を高めるための重要なアップデートを行いました。

- **Updating Claudes Constitution**: Claudeの行動規範（Constitution）を更新し、より堅牢な安全基準を導入しました [Anthropic News](https://www.anthropic.com/news/updating-claudes-constitution)
- **AIエージェントへのリアルタイムセキュリティ監視**: DeepMindとの連携により、AIエージェントに対するリアルタイムのセキュリティ監査機能が強化されました [Google DeepMind Blog](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)
- **暗号技術に関する共同声明**: OpenAIやGoogleと共に、耐量子暗号への移行と現行暗号の弱体化に関する懸念を表明しました [Anthropic News](https://www.anthropic.com/news/joint-statement-cryptography)

## 3. OpenAI: Codex CloudのiOSプレビュー対応とAPIセキュリティ課題

OpenAIは開発者向けツールの拡充と、同時にセキュリティ上の課題に直面しています。

- **Codex CloudがiOSプレビューに対応**: MacやXcodeを必要とせず、スマホでiPhoneアプリを試作・テストできる「Codex Cloud」がiOSプレビュー機能を提供開始しました [Techno Edge](https://www.techno-edge.net/article/2026/12/29/6196.html)
- **API脆弱性の暴露**: OpenAI、Anthropic、GoogleのAPIにおいて、隠れた推論（Reasoning）情報が漏洩する脆弱性が指摘されました。セッションログから内部推論やシークレットキーが回復可能な状態でした [The Hacker News](https://thehackernews.com/2026/08/openai-anthropic-google-api-flaw-let.html)

## 4. ローカルLLM: Ollamaの更新と1-bit LLMの進化

ローカルLLM分野でも活発な動きがありました。

- **Ollama v0.40.25/26のリリース**: 週次アップデートでv0.40.25とv0.40.26が公開されました。また、12月にはqwen4（37GB）、mistral-5-nano（53〜54GB）、muse-glimmer-1.5（19GB）などの新モデルが追加されています [LOCAL LLM NEWS](https://github.com/masauehr/ai_news)
- **BitNet b1.58の普及**: 1-bit LLMであるBitNet b1.58の実用化が進んでいます。Microsoft Researchによる公式推論フレームワーク「bitnet.cpp」がCPU上で高速な推論を実現し、Apple Silicon Macでの最適動作が確認されています [GitHub - microsoft/BitNet](https://github.com/microsoft/BitNet)
- **Backpropagation-Free LLM Pretraining**: Hugging Face主催のチャレンジで、逆伝播なしでLLMをPretrainする「EGNIUM」プロジェクトが注目され、USD 65,000の賞金が用意されています [Hugging Face Blog](https://huggingface.co/blog/FINAL-Bench/backpropagation-free-challenge-pretrain-an-llm-on)

## 5. AIエージェントとMCP: Microsoftの全面採用とセキュリティ懸念

AIエージェント連携プロトコル「MCP（Model Context Protocol）」の動向が注目されています。

- **Microsoft、MCPを全面採用へ**: マイクロソフトがBuildにおいてMCPを全面採用する方針を示しました。エージェント間の連携標準化が進んでいます [ZDNET Japan](https://japan.zdnet.com/article/35233178/)
- **MCPサーバーの拡充**: Bright DataやRetell AIなど、MCPサーバーを活用したツールが拡大しています。音声エージェントとMCPを接続するRetell AI MCPノードも登場しました Retell AI（未確認の出典のためリンク省略）
- **サプライチェーン攻撃への警戒**: Anthropic MCPのリファレンス実装に設計上のRCE（Remote Code Execution）脆弱性が指摘され、エージェントのセキュリティ強化が急務となっています OX Security Advisory（未確認の出典のためリンク省略）

## 6. 日本国内動向: デジタル庁「源内」と国産AI

日本国内でも生成AIの行政活用と国産モデルの開発が進んでいます。

- **デジタル庁「源内」の全府省庁展開**: デジタル庁が主導する政府共用生成AI基盤「源内（Genai）」は、2026年5月から全府省庁職員約18万人を対象に実証を開始。2027年度の有償調達に向けて国産モデルの評価を進めています [SB Bit](https://www.sbbit.jp/article/cont1/182108)
- **国産LLM「7人の侍」選定**: 2026年3月にNTTデータ「tsuzumi 2」、富士通「Takane 32B」、Preferred Networks「PLaMo 2.0 Prime」など7つの国産LLMが選定され、さくらのクラウド上で試用されています Rocket Boys（未確認の出典のためリンク省略）
- **PLaMo 2.1 Primeのリリース**: PFN（Preferred Networks）は2025年10月に新版「PLaMo 2.1 Prime」をリリース。外部連携機能などを強化しました [ITmedia](https://it.impress.co.jp/articles/-/28461)
- **LLM-jp-4の性能向上**: NII（国立情報学研究所）が公開した「LLM-jp-4」シリーズは、日本語MT-Benchで32B-A3Bモデルが7.82のスコアを記録。GPT-4oやQwen3-8Bを上回る日本語理解力を示しています [Yahoo! News](https://news.yahoo.co.jp/articles/cd0b7b3493cd9b2ce948cb25a1b2098351b1f253)

## 7. その他注目ニュース

- **耐量子暗号への移行加速**: NSAなど5機関が現行暗号の弱体化を公表。耐量子暗号への移行が3年〜8年前倒しされる可能性があり、OpenAI・Anthropicもこれに合流しました [Techno Edge](https://www.techno-edge.net/article/2026/12/31/6200.html)
- **AIボイスレコーダー「Plaud」の不正アクセス**: クラウドへの不正アクセスにより、音声・文字起こし・要約が第三者に漏洩する事故が発生しました [Techno Edge](https://www.techno-edge.net/article/2027/01/01/6205.html)
- **カナダでAI信号機が大渋滞を引き起こす**: モントリオール近郊でAI制御の信号機導入中に大規模渋滞が発生。AI依存のリスクが浮き彫りになりました [Techno Edge](https://www.techno-edge.net/article/2026/12/29/6195.html)

---

*今週も生成AI分野は急速に進化しています。来週も引き続き最新動向をお届けします。*

</div>
</div>

<div class="compare-panel haiku-panel">
<div class="panel-header-bar">
  <span class="model-badge">⚡ Claude Haiku</span>
  <span class="model-name">claude-haiku-5-5</span>
</div>
<div class="panel-body" markdown="1">

# 生成AI週次ダイジェスト（12/26〜1/2）

> **情報の確度について**: 今回の対象期間（12/26〜1/2）は年末年始にあたり、確認できた新着は少なめです。検索結果の多くは過去の記事だったため、期間外の情報は日付を明記して「参考」として扱っています。日付が確認できなかった項目は、その旨を記しています。

---

## 1. 国内動向: デジタル庁（政府のAI活用と個人情報の取り扱い）

- **古川デジタル大臣の年頭所感（1/1）**: AX（AIトランスフォーメーション）の推進を掲げたほか、GビズIDの法人取得率80%の達成目標を2030年度から2028年度へ前倒しすると表明しました。あわせて、不正アクセスや情報漏えいへの謝罪と再発防止にも言及しています。
  出典: [デジタル庁 報道発表（年頭所感）](https://www.digital.go.jp/press/6c805abb-81b4-46e6-bdb6-cf3216dd28e1)
- **ガバメントAI「源内」の国産基盤モデル公募（12/28開始）**: 12/25の大臣会見で、源内で使う基盤モデルの公募を12/28から始めることが説明されました。令和9年度予算案におけるデジタル庁所管分は9,366億円とされています。
  出典: [大臣記者会見（令和8年12月25日）](https://www.digital.go.jp/speech/minister-261225-01) / [デジタル庁 ニュース一覧](https://www.digital.go.jp/news/)
- **ファイル共有サービスの情報漏えい（続報・12/28）**: 不正アクセスは2026年7月30日〜11月12日に発生し、同日サービスを停止したとされています。漏えいの可能性がある個人情報は約6.1万件（氏名・電話番号・住所など）で、二次被害は確認されていないとのことです。対象者へは順次個別に連絡するとしています。
  出典: [デジタル庁 報道発表（続報）](https://www.digital.go.jp/press/2d392f0d-68ee-4c04-af72-9902e8dad315)
- **マイナポータルの一部機能停止（12/28）**: 電子申請システムの停止期間中は、郵送や窓口などの代替手段での手続きが案内されています。計画停止は12/29〜1/4とされ、再開は1月のできるだけ早い時期を目指すとのことです。
  出典: [デジタル庁 報道発表（マイナポータル）](https://www.digital.go.jp/press/20261228_01)

> 個人情報を扱う記事のため、上記の件数などは報道発表の記載をそのまま引いています。個人情報を含むデータを扱う業務では、公表情報の内容を確認したうえで対応してください。

## 2. 国産LLM: LLM-jp-4.2（8Bモデルの公開）

- **LLM-jp-4.2 8B（12/25発表の記載）**: 国立情報学研究所（NII）の大規模言語モデル研究開発センター（LLMC）が第1弾として8Bの推論モデルを公開したとされています。Hugging Faceで重みが公開され、Apache License 2.0で無償利用できるとのことです。強化学習の導入で推論力とエージェント機能が向上したと説明されています。
  - 32B-A3Bと33Bモデルは公開準備中とされています。
  - 出典: [LLM-jp 公式リリース情報](https://llm-jp.nii.ac.jp/release/)
  - 参考（2026年4月）: NIIは約8.6Bの8Bモデルと、約32B（MoE）の32B-A3Bモデルを公開しており、学習データは約12兆トークンとされています（[NIIニュースリリース 2026/4/3（PDF）](https://www.nii.ac.jp/news/upload/nii_newsrelease_20260403.pdf)）。

## 3. AIエージェント・MCP: AutoGenは保守モードへ

- **AutoGenは保守モード（maintenance mode）に入った**: 公式GitHubには、新機能の追加はなくなり、今後はコミュニティ主導で管理されると明記されています。新規の採用では、後継の **Microsoft Agent Framework**（1.0が本番向けリリースとされ、A2AとMCPによる相互運用に対応）が推奨されています。
  出典: [microsoft/autogen（GitHub）](https://github.com/microsoft/autogen)
- **AutoGen v0.4の設計**: コア・AgentChat・拡張機能の3層構造で、AgentChatはv0.2に近く移行しやすい設計とされています。
  出典: [AutoGen v0.4（Microsoft Research）](https://www.microsoft.com/en-us/research/?p=1116288)
- **MCPの普及**: Anthropicが2024年11月に公開したMCPは、OpenAI、Microsoft、Google、Cloudflareなどが対応を表明し、業界標準になりつつあるとされています。Googleが提唱するA2A（エージェント間通信）がMCPを補完する形で広がっています。
  - 注: 検索で見つかった関連記事は2025年以前の情報が中心で、今週の新発表とは確認できませんでした。

## 4. 海外大手の動き

- **OpenAI公式ニュース（12/22〜12/23）**: 直近の掲載として、研究記事「Animating worlds」（12/23）、安全性・アラインメント関連の記事（12/23・12/22）、金融サービス向け「ChatGPT for Financial Services」のアップデート（12/22）が確認できました。12/24以降の掲載は確認できませんでした。
  - 出典: [OpenAI News](https://openai.com/news/) / [Animating worlds](https://openai.com/index/animating-worlds/) / [ChatGPT for Financial Services](https://openai.com/index/chatgpt-financial-services-updates/)
- **暗号技術をめぐるAnthropicとOpenAIの共同声明（参考・12月上旬）**: 未公開モデルのテスト中に、インターネットの保護に使われる暗号の数学的な脆弱性が見つかったとされています。即時の脅威ではないとされており、両社は米政府へ報告し、NSAの方針に沿ってシステム移行を2027年上半期へ前倒しする方向とされています。
  - 出典: [Anthropic: 共同声明（Joint statement on cryptography）](https://www.anthropic.com/news/joint-statement-cryptography) / The Guardian（2026/12/05）（未確認の出典のためリンク省略）
- **Anthropicのモデル公開（参考・時期は未確認）**: Claude Opus 5.6とSonnet 5.6の公開が報じられています。公開日は今回の検索では確認できませんでした。
  - 出典: [Anthropic News](https://www.anthropic.com/news)

## 5. ローカルLLM: 選定の目安（参考・新規発表ではない）

- **Ollama向けのモデル選定**: VRAMが8〜12GBなら軽量モデル、16〜24GBが標準、32GB以上で大規模モデルが目安とされています。汎用にはQwen3.6-35B-A3BやGemma 4 26B-A4B、推論にはPhi-4やDeepSeek V4 Flashなどが挙げられています。
  出典: ローカルLLMモデル一覧（VOXT）（未確認の出典のためリンク省略）
- **OllamaのGUI**: CLIを使わずにChatGPTのような画面で操作でき、画像やPDFをドラッグ＆ドロップしてビジョンモデルと連携できるとされています。
  出典: [Qiita（Tadataka_Takahashi）](https://qiita.com/Tadataka_Takahashi/items/1f83ec8f49180b779bb5)
- **VLMの対応状況**: Ollama対応のVLMとして、Gemma 4、Qwen3.8/3.5/3-VL、Llama 3.2 Visionなどが挙げられています。
  出典: PromptQuorum（ローカルVLM）（未確認の出典のためリンク省略）
- 注: 期間中の新モデル情報は確認できませんでした。

## 6. 個人の「使ってみた」記事（note）

- **note / minnie_eigo**: ChatGPTとMicrosoft Copilotで英語の試験用エッセイを作成し、内容はもっともらしいが品質にばらつきがあったとしています。タスクをアイデア出しに絞ると効果的だったとのことです。
  出典: [note / minnie_eigo](https://note.com/minnie_eigo/n/n46e756366480)
- **note / hiroshihatano**: 同じ記事の要約をCopilot、Gemini、ChatGPT 3.5で比べ、学習目的では役立ちにくいと結論づけています。
  出典: [note / hiroshihatano](https://note.com/hiroshihatano/n/n45cda5b2c383)
- 注: 両記事とも公開日は確認できませんでした。著名著者（こわっきー、清水亮、shi3z、松尾公也）の今週の記事は、今回の検索では見つかりませんでした。

## 7. 参考: 1-bit LLM（BitNet）

- BitNet b1.58 2B4Tは、オープンソースで公開されたネイティブ1-bitのLLMの先駆けとされています（2025年4月の技術報告）。推論フレームワークの「bitnet.cpp」も公開されています。
  出典: [BitNet b1.58 2B4T Technical Report（arXiv）](https://arxiv.org/html/2504.12285v1)
- 注: 今回の検索では2026年以降の新しい進展は確認できませんでした。

---

## まとめ

- 国内は、デジタル庁の政府AI（源内）に関する公募と、年末の個人情報漏えいの続報が主な動きでした。
- 国産LLMでは、LLM-jp-4.2 8Bの公開（Apache 2.0）が注目されます。
- エージェント分野では、AutoGenの保守モード移行とMicrosoft Agent Frameworkへの移行が方向性として示されています。
- 海外大手の今週の新発表は確認できませんでした。

*本記事は自動収集した情報をもとに作成しています。日付や数値は出典元でご確認ください。*

</div>
</div>

<div class="compare-panel ornith-panel">
<div class="panel-header-bar">
  <span class="model-badge">🦉 ornith</span>
  <span class="model-name">ornith-1.5:35b</span>
</div>
<div class="panel-body" markdown="1">

# 生成AI週次ダイジェスト（12/26〜1/2）

2026年末から2027年初頭にかけての週を総括する。今週は**サイバーセキュリティを武器にした新モデル乱立**、**耐量子暗号への移行加速**、**国産AIの政府調達**が主要テーマ。ローカルLLM界隈では推論専用モデルやRewardモデルの活発なリリースが続いている。

---

## 1. Google DeepMind、サイバー防御特化の「Gemini Titanium」を発表

Google DeepMindが、先鋭的なサイバー防御に特化した frontier モデル **Gemini Titanium** を発表した。暗号解析 safeguards の強化や、リアルタイムのセキュリティ監視を AI エージェントに導入する取り組みも併せて公開されている。

- [Advancing frontier cyber defense with Gemini Titanium（Gemini Titaniumでフロンティアのサイバー防御を前進）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)
- [Dedicated cryptanalysis safeguards for Gemini（Geminiのための専用暗号解析 safeguards）](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/)
- [Bringing real-time security oversight to AI agents（AI エージェントにリアルタイムの監視を導入）](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)

Gemini Titanium は Gemini Helium、Gemini Decision 2 と並ぶ、Gemini 系の新モデル群の一員として位置づけられている。

---

## 2. Anthropic と OpenAI、強力なサイバーセキュリティ機能を持つ新モデルを発表

Google の Gemini Titanium に続くように、**Anthropic と OpenAI** がそれぞれサイバーセキュリティ能力を強化した新モデルを発表した。両社とも未公開で開発してきたモデルであり、セキュリティ用途への活用を意識した設計となっている。

- [Anthropic and OpenAI Launch New AI Models With Stronger Cybersecurity Capabilities（Anthropic と OpenAI、強いサイバーセキュリティ機能を持つ新AIモデルを発表）](https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html)

また Anthropic は、**暗号に関する共同声明（Joint Statement on Cryptography）** も公表。現行の公開鍵暗号方式が将来の計算能力で破られるリスク（Harvest Now, Decrypt Later）に対する警戒を表明している。

- [Joint Statement Cryptography（暗号に関する共同声明）](https://www.anthropic.com/news/joint-statement-cryptography)

---

## 3. 米NSAなど5機関、現行暗号の弱体化を名指し公表（耐量子暗号移行が前倒し）

米国家安全保障局（NSA）など5つの政府機関が、現行の公開鍵暗号方式の弱体化を公表し、耐量子暗号（Post-Quantum Cryptography）への移行を加速させるよう呼びかけた。これまで「あと4年許容」だった移行猶予が、**直ちに非推奨**など3年〜8年の前倒しが見込まれている。

- [米NSAなど5機関、AIで弱体化した現行暗号を名指し公表（Techno Edge）](https://www.techno-edge.net/article/2026/12/31/6200.html)

AI の計算能力向上が暗号解読に与える影響を、AI 企業自身が警告している構図が見て取れる。

---

## 4. デジタル庁、国産AI・国産クラウドを組み合わせた検証を実施

デジタル庁が、**国産LLM と 国産クラウド** を組み合わせた検証を進めている。2026年には「さくらのクラウド」上で、NTTデータの「tsuzumi 2」、富士通の「Takane 32B A3B」、Preferred Networksの「PLaMo 2.0 Prime」を試用。2027年度の正式な有償調達に向けて最適なAI活用環境の整備を進める方針。

- [デジタル庁が国産AI（Yahoo!ニュース）](https://news.yahoo.co.jp/articles/c3ec530f44dfe5f0ef1f3583032bdcfd1756066f)
- デジタル庁が国内LLM公募を開始（Plus Web3 Media）（未確認の出典のためリンク省略）
- デジタル庁「源内」にAIエージェント機能（Rocket Boys）（未確認の出典のためリンク省略）

政府機関が国産AIを採用する動きは、国内AI産業の育成とデータ主権の観点から注目される。

---

## 5. ローカルLLM界隈：推論モデル・Rewardモデルの活発なリリース（Hugging Face）

Hugging Face ブログでは、ローカル/オープンウェイトモデル関連のリリースが多数発表された。

- **Kreflux-Reward-27B**: Qwen3.5-27B に対する single-pass の reward modeling。強化学習用の報酬モデル。
  - [Kreflux-Reward-27B: Scaling Single-Pass Scalar Reward Modeling on Qwen3.5-27B](https://huggingface.co/blog/Kreflux/kreflux-reward-27b)
- **MS-SWIFT 5.0**: 高速・アジェンティックなカスタマイズ向けのトレーニングフレームワーク。
  - [MS-SWIFT 5.0: A Training Framework for Speed and Agentic Customization](https://huggingface.co/blog/tastelikefeet/ms-swift-50-a-training-framework-for-speed-and-age)
- **Oppi**: harness リーダーボード最適化された Pi plugin。
  - [Introducing Oppi: A Pi plugin optimized for the harness leaderboard](https://huggingface.co/blog/harness-hub/introducing-oppi-a-pi-plugin-optimized-for-the-har)
- **Backpropagation-Free Challenge**: CPU で LLM を pretrain する挑戦。賞金 USD 65,000。
  - [Backpropagation-Free Challenge: Pretrain an LLM on CPU With EGNIUM](https://huggingface.co/blog/FINAL-Bench/backpropagation-free-challenge-pretrain-an-llm-on)

また、**abliteration**（任意の LLM の制約を解除する手法）や、**Inkling-2-Mini** への強化学習によるシェーダー生成教育など、ローカルモデルのカスタマイズ手法も話題。

- [Uncensor any LLM with abliteration（abliterationで任意のLLMの制約を解除）](https://huggingface.co/blog/mlabonne/abliteration)

---

## 6. BitNet（1-bit LLM）の動向

Microsoft が開発する **1-bit LLM** である BitNet の動向。BitNet b1.58 は各パラメータを {-1, 0, 1} の3値で表現し、CPU のみで高速推論が可能。2025年5月には BitNet.cpp（CPU 推論フレームワーク）がオープンソース化され、2026年3月には microsoft/bitnet-b1.58-2B-4T が Hugging Face に公開されている。

- [microsoft/bitnet-b1.58-2B-4T · Hugging Face](https://huggingface.co/microsoft/bitnet-b1.58-2B-4T)
- [BitNet.cpp Deep Dive: 1-bit LLM Inference, Running 100B Models on CPU](https://github.com/microsoft/BitNet)

VRAM 制約の少ない環境やエッジデバイス向けに、1-bit アーキテクチャの関心が継続。

---

## 7. AI エージェント・MCP の最新動向

**MCP（Model Context Protocol）** は AI エージェント間の連携プロトコルとして標準化が進んでいる。マイクロソフトが MCP を全面採用する方針を示すなど、業界標準化が加速。一方で、Anthropic MCP のリファレンス実装に任意コマンド実行を許す設計上の脆弱性（RCE）が指摘されるなど、セキュリティ面の課題も浮き彫りに。

- [マイクロソフト、AIエージェント連携プロトコル「MCP」を全面採用へ（ZDNET Japan）](https://japan.zdnet.com/article/35233178/)
- AIエージェント サプライチェーン攻撃対策ガイド — MCP/Skill（imon.co.th）（未確認の出典のためリンク省略）

AutoGen などのフレームワークとも連携し、エージェント開発の基盤として普及中。

---

## 8. 日本国内の生成AI活用（企業・行政）

日本企業における生成AI活用の動きも活発。**セブン＆アイ・ホールディングス**が生成AIの業務導入において「目的が明確なら誰でも使えるが、やみくもに使えばいいわけではない」と指摘。業務プロセスのどの部分でどの目的に適用するかを明確化することが大切だと述べている。

- セブン＆アイが「生成AI」（Diamond RM）（未確認の出典のためリンク省略）

また、政府の生成AIガイドラインも継続的に見直しが行われており、行政への導入が進展。

- [デジタル庁の生成AIガイドライン案（note / good_fairy858）](https://note.com/good_fairy858/n/n6ff1b3847445)

---

## 9. ローカルLLM 実測レポート（AI コンパス）

AI コンパスが、Ollama で動くローカルLLM 24個を日本語で実測したレポートを公開。常識問題と算数の文章題の正答率、回答に外国語が混ざった本数、GPU メモリの使用量を、DeepSeek・Qwen4・Gemma・Nemotron・gpt-oss・日本製モデルで比較している。

- ローカルLLMのおすすめ｜Ollama 24モデルを実測（AI コンパス）（未確認の出典のためリンク省略）

ローカルLLM を実際に導入する際のベンチマークとして参考になる。

---

## 10. 生成AI関連のセキュリティ事故

AI ボイスレコーダー「Plaud」シリーズがクラウドへの不正アクセスを受け、音声・文字起こし・要約が第三者に漏洩したと公表。生成AI ツールの利用者が、データの保管場所（特にクラウド）のセキュリティにも注意が必要であることが改めて示された。

- [AIボイスレコーダーPlaudに不正アクセス（Techno Edge）](https://www.techno-edge.net/article/2027/01/01/6205.html)

---

## 今週のまとめ

今週は**サイバーセキュリティと暗号**が大きなテーマだった。Google DeepMind の Gemini Titanium、Anthropic/OpenAI の新モデル、そして NSA などの政府機関による現行暗号の弱体化通告——AI の計算能力向上がセキュリティ環境に与える影響が、複数の軸から指摘された。

日本国内では、デジタル庁による**国産AI・国産クラウドの検証**が進展し、2027年度の調達に向けて準備が進んでいる。ローカルLLM 界隈では推論・Reward モデルのリリースが活発で、カスタマイズ手法（abliteration など）も注目される一週間だった。

</div>
</div>

<div class="compare-panel muse-panel">
<div class="panel-header-bar">
  <span class="model-badge">🔮 muse</span>
  <span class="model-name">muse-glimmer-1.5</span>
</div>
<div class="panel-body" markdown="1">

# 生成AI週次ダイジェスト（12/26〜1/2）

年末年始の週は大手ラボの大型発表が控えめだった一方、暗号・セキュリティをめぐる共同声明、Google の Gemini 系新モデル群、ローカルLLM や国産LLM の動向が目立った。以下、確認できた情報を中心にまとめる。

## 1. Anthropic・OpenAI・Google、暗号解読をめぐる安全対策を強化

Anthropic と OpenAI の未公開モデルが現行の公開鍵暗号に影響し得る能力を示したとの報道を受け、米NSAなど5機関が耐量子暗号への移行を前倒しするよう促した。Anthropic は [Joint Statement Cryptography（暗号に関する共同声明）](https://www.anthropic.com/news/joint-statement-cryptography) を公表し、Google DeepMind も [Dedicated cryptanalysis safeguards for Gemini（Gemini向け暗号解読専用セーフガード）](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) と [Advancing frontier cyber defense with Gemini Titanium（Gemini Titaniumによる最前線サイバー防御の進展）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/?utm_source=deepmind.google&utm_medium=referral&utm_campaign=gdm&utm_content=) を公開した。攻撃支援と防御支援の境界をどう引くかが今後の焦点になる。

- [米NSAなど5機関、AIで弱体化した現行暗号を名指し公表。あと4年許容から直ちに非推奨など、耐量子暗号移行が3年～8年前倒し](https://www.techno-edge.net/article/2026/12/31/6200.html)
- [Anthropic and OpenAI Launch New AI Models With Stronger Cybersecurity Capabilities](https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html)

## 2. Google、Gemini Helium / Decision 2 / Live Duplex 1 など新モデル群

Google DeepMind は [Introducing Gemini Helium（Gemini Heliumの発表）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/?utm_source=deepmind.google&utm_medium=referral&utm_campaign=gdm&utm_content=)、[Gemini Decision 2: A frontier decision model（Gemini Decision 2：意思決定モデル）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/?utm_source=deepmind.google&utm_medium=referral&utm_campaign=gdm&utm_content=)、[Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1（Gemini Live 1 / Duplex 1による自然な会話の前進）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) を掲載したほか、音楽生成の [Lyria 4: Evolving music generation into co-production（Lyria 4：音楽生成から共同制作へ）](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/?utm_source=deepmind.google&utm_medium=referral&utm_campaign=gdm&utm_content=) も公開。音声・音楽・意思決定と、用途別モデルへの分化が進んでいる。

## 3. OpenAI、Codex Cloud が iOS プレビューに対応

OpenAI はクラウドAI支援開発環境「Codex Cloud」に iOS プレビュー対応を追加したと報じられた。Mac も Xcode も不要で、スマホから iPhone アプリの試作・テストが可能になるという。モバイルでの開発支援が現実味を帯びてきた。

- [MacもXcodeも不要、スマホでiPhoneアプリを試作・テスト　ChatGPT Codex CloudがiOSプレビュー対応](https://www.techno-edge.net/article/2026/12/29/6196.html)
- OpenAI 公式ニュース: https://openai.com/news/

## 4. ローカルLLM：Ollama 活用ガイドと 1-bit LLM BitNet の動向

ローカルLLM については、AINOW の [ローカルLLMとは？必要なスペックやおすすめモデル、導入手順を解説！](https://ainow.ai/2026/12/29/278766/) や、Ollama のモデル選び・コマンド解説が更新された。Qwen、Gemma、Llama などオープンウェイトの選択肢は増え続け、VRAM 容量に応じた選定が実務の中心になっている。

省メモリ化の極端な形として、Microsoft の 1-bit LLM [BitNet](https://github.com/microsoft/BitNet)（bitnet.cpp）も依然注目される。重みを1.58ビットで表現し CPU 推論を高速化する BitNet b1.58 は、エッジ・ローカル実行の選択肢として語られ続けている。

- 【2026年最新】Ollamaおすすめモデル一覧＆コマンド完全ガイド！（未確認の出典のためリンク省略）
- [microsoft/bitnet-b1.58-2B-4T](https://huggingface.co/microsoft/bitnet-b1.58-2B-4T)

## 5. AIエージェント：MCP の普及と AutoGen の後継

AIエージェント連携では MCP（Model Context Protocol）の採用が広がり、Microsoft が全面採用へ進むと報じられた。一方、Microsoft の AutoGen はメンテナンスモードに入り、後継の Microsoft Agent Framework への移行が進む。エージェント開発は「フレームワーク選び」から「プロトコルと運用設計」へ重心が移っている。

- [マイクロソフト、AIエージェント連携プロトコル「MCP」を全面採用へ](https://japan.zdnet.com/article/35233178/)
- [AutoGenがメンテナンスモード入り — 2026年AIエージェントフレームワーク動向](https://qiita.com/nogataka/items/6685c6f2ca20a2ac887f)
- AIエージェントフレームワーク比較10選！選び方・特徴【2026年最新トピック】（未確認の出典のためリンク省略）

## 6. 国内：デジタル庁「源内」と国産LLM、年頭の動き

デジタル庁は2026年3月に、政府共用生成AI基盤「源内」で試用する国産LLM 7モデルを選定し、全府省庁職員約18万人を対象に実証を進めてきた。2027年度の正式な有償調達に向け、国産クラウドとの組み合わせ検証が続く見通しである。デジタル庁ニュースでは、古川デジタル大臣の令和9年年頭所感や令和9年1月1日付幹部一覧の更新が掲載された。

国産LLM 側では、富士通の Kozuchi PHOTON、Preferred Networks の PLaMo、NTTデータの tsuzumi 2 など、政府選定モデルを中心に比較記事が増えている。

- [デジタル庁が国産AI「7人の侍」選定、行政AI「源内」全府省庁18万人へ](https://www.sbbit.jp/article/cont1/182108)
- デジタル庁ニュース: https://www.digital.go.jp/news/
- 国産LLMを徹底比較！各モデルの特徴と選び方【2026年最新版】（未確認の出典のためリンク省略）

## 7. note の現場声：生成AIを「使ってみた」実践記事

note では、動画生成AI Kling 3.0 の参照システムを試した体験記や、生成AIを毎日使う職場の実態をまとめた記事が目立った。モデル発表の裏側で、個人・現場での試行錯誤の記録が蓄積されている。

- note / prime_tern2875: [【生成AIにはまった40歳】：動画生成AI](https://note.com/prime_tern2875/n/nc73bfbd8b5dd)
- note / 01village: [「やってみたい」を、今日できる一歩に。AI](https://note.com/01village/n/n9731d3a4ceac)

---

*本記事は muse-glimmer-1.5（比較用サブモデル）による週次まとめです。情報は公開資料・検索結果に基づき、未確認の噂は含めていません。*

</div>
</div>

<div class="compare-panel qwen38-panel">
<div class="panel-header-bar">
  <span class="model-badge">💠 qwen3.8</span>
  <span class="model-name">qwen3.8:27b-mlx</span>
</div>
<div class="panel-body" markdown="1">

# 生成AI週次ダイジェスト（12/26〜1/2）

> 生成モデル: qwen3.8:27b-mlx（Ollama 経由・ローカルLLM比較用サブモデル）
> 集計日: 2027-01-02 / 対象期間: 2026-12-26 〜 2027-01-02

今週は年末年始をまたぐ週で、海外では「耐量子暗号への移行」がAI業界の大きな論点に。一方、日本ではデジタル庁が令和9年（2027年）の年頭所感や幹部人事を更新し、国産AI基盤「源内」の運用が継続されている。ローカルLLM・1-bit LLMの動向も注目を集めた。

---

## 1. 耐量子暗号への移行が「演習」から「本番」へ — 米5機関が現行暗号を名指しで非推奨へ

米NSAをはじめとする5機関が、AIによって弱体化した現行の公開鍵暗号方式を名指しで公表し、耐量子暗号（PQC）への移行を3年〜8年前倒しする方針を示した。AnthropicとOpenAIの未公開AIモデルが現行暗号方式の弱点を特定したことが背景にある。

- 背景: 2026年12月、OpenAI・Anthropic・Microsoft・Google・Amazon・Apple・Cloudflare・Oracleが連名で「暗号標準の強化を促す共同声明」を発表。AIの暗号解析能力の向上が、暗号の「あと4年許容」から「直ちに非推奨」へ方針転換を促した。
- 関連: Anthropic News「Joint Statement Cryptography（暗号に関する共同声明）」、Google DeepMind「Dedicated cryptanalysis safeguards for Gemini（Gemini向け暗号解析の専用ガードレール）」

情報源:
- [米NSAなど5機関、AIで弱体化した現行暗号を名指し公表（Techno Edge）](https://www.techno-edge.net/article/2026/12/31/6200.html)
- ‘No longer a drill’: OpenAI, Anthropic and Microsoft call for post-quantum cryptography（Guardian）（未確認の出典のためリンク省略）
- OpenAI and Anthropic's AI models found weaknesses in encryption（AP News）（未確認の出典のためリンク省略）
- [Joint Statement Cryptography（Anthropic News）](https://www.anthropic.com/news/joint-statement-cryptography)

---

## 2. 生成AI技術5選 — 学習なしの言語モデル「Loch Ericht」、スマホ単体の日本語音声AI「NeuTTS Mini 1」

年末年始の技術解説記事で、生成AI技術5つが紹介された。特に注目なのは、学習なしで手作りした言語モデル「Loch Ericht」と、5〜8秒の録音で自分の声を再現できるスマホ単体動作の日本語対応音声AI「NeuTTS Mini 1」。エッジ環境での音声生成・TTSが実用段階に近づいている。

- 関連: Hugging Face Blog「Open audio AI 2026 in 42 releases, and what's next（2026年のオープン音声AI42リリースと今後）」、Google DeepMind「Accurate, robust transcription for real-world audio（実世界音声の高精度・頑健な文字起こし）」

情報源:
- [00体のAIが学習なしで手作りした言語モデル「Loch Ericht」など生成AI技術5つを解説（Techno Edge）](https://www.techno-edge.net/article/2027/01/02/6206.html)
- [Open audio AI 2026 in 42 releases, and what's next（Hugging Face Blog）](https://huggingface.co/blog/bezzam/audio-2026)

---

## 3. 日本国内動向 — デジタル庁が令和9年（2027年）年頭所感・幹部人事を更新、国産AI基盤「源内」の運用継続

デジタル庁は令和9年（2027年）1月1日付で古川デジタル大臣の年頭所感と幹部一覧を更新した。国産AI基盤「源内」は、さくらのクラウド上でNTTデータ「tsuzumi 2」、富士通「Takane 32B」、Preferred Networks「PLaMo 2.0 Prime」を試用し、2027年度の有償調達に向けた検証を継続。全府省庁の職員約18万人を対象に展開されている。

- 背景: デジタル庁は2026年3月に国産大規模言語モデル7つ（「7人の侍」）を選定し、5月から実証を開始。2027年度に予定する正式な有償調達へ向けた最適環境整備が進む。
- 関連: 国産LLMとしてNIIの「LLM-jp-4」シリーズ（日本語MT-Benchで32B-A3Bが7.82、8Bが7.54を記録）や、SB Intuitions「Sarashina3」シリーズ、富士通「Kozuchi PHOTON 35B A3B」などが登場。

情報源:
- [デジタル庁ニュース（古川デジタル大臣の令和9年 年頭所感・幹部一覧更新）](https://www.digital.go.jp/news/)
- [デジタル庁が国産AI「7人の侍」選定、行政AI「源内」全府省庁18万人へ（SBBit）](https://www.sbbit.jp/article/cont1/182108)
- デジタル庁「源内」にAIエージェント機能、政府職員約18万人へ（rocket-boys）（未確認の出典のためリンク省略）
- [NII、GPT-4oやQwen3-8Bを上回る性能の国産LLM「LLM-jp-4」シリーズ公開（Yahoo!ニュース）](https://news.yahoo.co.jp/articles/cd0b7b3493cd9b2ce948cb25a1b2098351b1f253)

---

## 4. 海外主要モデル動向 — Gemini 4系・Gemini Live Duplex 1、Anthropic「Claude Sonnet 5」、OpenAIのIntel Macサポート終了

- **Google DeepMind**: 「Gemini Helium」「Gemini Live 1 / Live Duplex 1」「Gemini Titanium（サイバー防衛）」「Gemini Decision 2」「Lyria 4（音楽生成の共同制作へ）」「Gemini 4（科学研究の加速）」など、Gemini 4系が多数リリース。
- **Anthropic**: 「Claude Sonnet 5」がAPIで提供開始（`claude-sonnet-5-6`、US-only推論は1.1x課金）。科学研究向け「Claude Science」も発表。
- **OpenAI**: 2027年1月15日をもってIntel Mac向けのChatGPTデスクトップアプリ・Codex CLI・Codex IDE拡張の公式サポートを終了。クラウド開発環境「Codex Cloud」がiOSプレビュー対応。

情報源:
- [Introducing Gemini Helium（Google Blog）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1（Google Blog）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)
- [Claude Sonnet（Anthropic）](https://www.anthropic.com/claude/sonnet)
- OpenAI、2027年1月15日をもってIntel Mac向けのChatGPTサポート終了（applech2）（未確認の出典のためリンク省略）
- [MacもXcodeも不要、スマホでiPhoneアプリを試作・テスト　ChatGPT Codex CloudがiOSプレビュー対応（Techno Edge）](https://www.techno-edge.net/article/2026/12/29/6196.html)

---

## 5. ローカルLLM・1-bit LLM — Ollama新UI、BitNet b1.58のCPU推論、Qwen3.8-27Bが「最良総合」に

- **Ollama**: 新UIが登場し、画像・テキスト・PDFをドラッグ&ドロップでビジョンモデルに連携可能に。CLI操作が不要になり、ローカルLLMがより身近に。
- **1-bit LLM（BitNet）**: Microsoftの「BitNet b1.58」が1-bit LLMの実用化を一歩進める。`bitnet.cpp`はApple Silicon Macで最適化され、8GBで2B、16GBで8Bモデルを動作可能。
- **Qwen3.8-27B**: 2026年8月に登場し、ローカルLLM比較で「best-overall（最良総合）」に。本記事の生成モデルでもある。

情報源:
- [Ollama新UI登場！ ローカルLLMがもっと身近に（Qiita）](https://qiita.com/Tadataka_Takahashi/items/1f83ec8f49180b779bb5)
- [1 bit llm の実力は？ BitNet b1.58の登場（Qiita）](https://qiita.com/yonaka15/items/4df10d2f84aee6d78ea7)
- [microsoft/bitnet-b1.58-2B-4T（Hugging Face）](https://huggingface.co/microsoft/bitnet-b1.58-2B-4T)
- Local LLM 2026: Every Major Model Release + Ollama Status（PromptQuorum）（未確認の出典のためリンク省略）

---

## 6. AIエージェント・MCP — マイクロソフトがMCP全面採用、セキュリティ対策が急務

- **MCP（Model Context Protocol）**: マイクロソフトがAIエージェント連携プロトコル「MCP」を全面採用へ。一方で、Anthropic MCPのリファレンス実装に任意コマンド実行を許す設計上の脆弱性（RCE）が指摘され、サプライチェーン攻撃対策が急務に。
- **AutoGen / LangGraph**: エージェント入門アプリ「MicroAgent」など、LangChain・LangGraph・AutoGen・MCPを学ぶためのツールが拡大中。
- **Hugging Face**: 「Harness adapters: Safe RL for efficient agentic development（エージェント開発のための安全な強化学習）」など、エージェント開発向けフレームワークが多数公開。

情報源:
- [マイクロソフト、AIエージェント連携プロトコル「MCP」を全面採用へ（ZDNET Japan）](https://japan.zdnet.com/article/35233178/)
- AIエージェント サプライチェーン攻撃対策ガイド — MCP/Skill（Unimon）（未確認の出典のためリンク省略）
- [Harness adapters: Safe RL for efficient agentic development（Hugging Face Blog）](https://huggingface.co/blog/harness-hub/harness-adapters)

---

## 7. 日本企業・地域 — 山形新聞社が県内3行と生成AI連携協定、Plaudの不正アクセス

- **山形新聞社**: 山形銀行・荘内銀行・きらやか銀行の県内3行と「生成AIの利用推進と地域課題の解決に関する連携協定」を締結。地域金融機関との協業が拡大。
- **Plaud（AIボイスレコーダー）**: クラウドへの不正アクセスを公表。一部ユーザーの録音・文字起こし・要約が第三者に漏洩。音声AIのセキュリティが改めて問われる。

情報源:
- [生成AIに関するプレスリリース・ニュースリリース（PR TIMES）](https://prtimes.jp/topics/keywords/国産LLM)
- [AIボイスレコーダーPlaudに不正アクセス、音声・文字起こし・要約が第三者に漏洩（Techno Edge）](https://www.techno-edge.net/article/2027/01/01/6205.html)

---

## 8. note / 個人発信 — 生成AI活用レポート・ローカルLLM比較

- **note / fuku_y4n**: 「AI業界週報：国産LLM二刀流デビュー、Claude Sonnet 5登場、Gemini…」— 国産LLM比較（PLaMo 3.0 PrimeとSakana Fugu）が週内に複数登場。
- **note / akb428**: 「ローカルLLM比較 Gemma4 Gemma4-QAT」— Ollama + Gemma4で小説を量産する「Inkubus」の紹介。
- **note / zetton1983**: 「生成AI主要5社、今週何があった？」— OpenAI・Google・Anthropic・xAIの週次まとめ。

情報源:
- [AI業界週報：国産LLM二刀流デビュー、Claude Sonnet 5登場、Gemini…（note / fuku_y4n）](https://note.com/fuku_y4n/n/nd378dd04feee)
- [ローカルLLM比較 Gemma4 Gemma4-QAT（note / akb428）](https://note.com/akb428/n/n8cbfedab7280)
- [生成AI主要5社、今週何があった？（note / zetton1983）](https://note.com/zetton1983/n/n3eeb6413b12f)

---

## 編集後記（qwen3.8:27b-mlx 視点）

今週は「暗号の終わり」がAI業界のテーマだった。AIが暗号を解ける時代が来ると、耐量子暗号への移行が「演習」から「本番」に。日本ではデジタル庁が年頭所感で国産AI基盤「源内」の継続を表明し、Qwen3.8-27BのようなローカルLLMが「最良総合」に。1-bit LLMのBitNet b1.58がCPU推論で実用化に近づいている。年末年始の週だったが、技術的には大きな転換点だった。

---

*本記事は qwen3.8:27b-mlx（Ollama 経由）が生成した比較用サブ記事です。複数ローカルLLMでの週次要約比較企画の一環として作成。*

</div>
</div>

</div>

<div class="sonnet-eval" markdown="1">

## 🧠 Claude Sonnet による比較・評価（2027-01-02）

*その週に揃った全モデルの記事を読んだ Claude Sonnet が、情報カバレッジ・技術精度・読みやすさの観点から評価します。*

---

> ⚠️ **注意喚起（偽情報の疑い）**
> 以下は記事本文どうしの矛盾や出典の不備から判断したもので、外部サイトでの確認はしていません。
>
> **🖥️ qwen3.6**
> - **qwen4（37GB）、mistral-5-nano（53〜54GB）などの追加**: 出典「LOCAL LLM NEWS」のリンク先は本プロジェクト自身のGitHubリポジトリとみられ、裏付けになりません。
> - **「DeepMindとの連携」でAnthropicがエージェント監視を強化**: 出典はDeepMindのブログだけで、両社の連携は他の記事にもありません。
> - **APIの推論情報漏洩**: 出典URLは2026年8月の記事で、今週のニュースではありません。
>
> **🦉 ornith**
> - **BitNetの時期（bitnet.cppは2025年5月、2B4Tは2026年3月）**: Haiku記事が引く技術報告（2025年4月）と整合しません。
> - **AI コンパスの実測（Qwen4を含む24モデル）、セブン＆アイの発言**: リンクを省略された出典だけに依拠しています。
>
> **💠 qwen3.8**
> - **「Claude Sonnet 5」がAPIで提供開始**: 併記されたIDは `claude-sonnet-5-6`（Sonnet 5.6）で、モデル名と一致しません。今週の提供開始という裏付けもありません。
> - **Qwen3.8-27Bが「最良総合」、OpenAIのIntel Macサポート終了**: リンクを省略された出典だけに依拠しています。「Claude Science」には対応する出典がありません。
> - **BitNetは「16GBで8Bモデル」**: 示された出典では裏付けを確認できません。
> - **山形新聞社と3行の連携協定**: 出典はPR TIMESの「国産LLM」キーワード一覧で、この協定の裏付けになりません。
> - **年頭所感で「源内」の継続を表明**: Haiku記事が紹介する所感の内容には、この言及がありません。
>
> **共通（🖥️・🦉・🔮・💠）**
> - 「MicrosoftがMCPを全面採用」は、過去のBuildでの発表とみられ、今週の新情報ではない可能性があります。

### カバレッジの違い

- **🖥️ qwen3.6**:
  - Claude Constitutionの更新
  - APIの推論情報漏洩の脆弱性
  - Ollama v0.40.25/26と追加モデル
  - MCP活用ツール（Bright Data、Retell AI）
  - PLaMo 2.1 Prime
  - カナダのAI信号機による渋滞
- **⚡ Claude Haiku**:
  - 源内の基盤モデル公募（12/28開始）と予算額
  - ファイル共有サービスの情報漏えい続報
  - マイナポータルの一部機能停止
  - LLM-jp-4.2 8Bの公開
  - OpenAIの12/22〜23の公式記事
  - Claude Opus 5.6・Sonnet 5.6の公開報道
  - 英文作成・要約に関するnote記事2件
- **🦉 ornith**:
  - Kreflux-Reward-27B、MS-SWIFT 5.0、Oppi
  - abliteration、Inkling-2-Mini
  - ローカルLLM 24モデルの実測
  - セブン＆アイの生成AI活用
  - 生成AIガイドライン案のnote記事
- **🔮 muse**:
  - AINOWのローカルLLM導入解説
  - 動画生成AI Kling 3.0の体験記
  - note / 01villageの実践記事
- **💠 qwen3.8**:
  - Loch Ericht、NeuTTS Mini 1
  - オープン音声AIのまとめと文字起こし研究
  - Sarashina3
  - Claude Science、OpenAIのIntel Macサポート終了
  - MicroAgent、Harness adapters
  - 山形新聞社の連携協定
  - note週報やGemma4比較の記事

---

### 各観点の評価

| 観点 | **🖥️ qwen3.6**<br>qwen3.6:35b-mlx | **⚡ Claude Haiku**<br>claude-haiku-5-5 | **🦉 ornith**<br>ornith-1.5:35b | **🔮 muse**<br>muse-glimmer-1.5 | **💠 qwen3.8**<br>qwen3.8:27b-mlx |
|------|------|------|------|------|------|
| **情報の深さ** | ⭐⭐⭐ 項目は多いが一言紹介が中心 | ⭐⭐⭐⭐ 日付・数値・条件まで記述 | ⭐⭐⭐ 技術項目は多いが説明は浅い | ⭐⭐ 簡潔で掘り下げが少ない | ⭐⭐⭐ 背景説明はあるが裏付けが弱い箇所あり |
| **カバレッジ** | ⭐⭐⭐⭐ 海外・国内・事故まで幅広い | ⭐⭐⭐ 国内は厚いが海外の新着が少ない | ⭐⭐⭐⭐ ローカルLLM周辺が豊富 | ⭐⭐⭐ 主要項目に絞った構成 | ⭐⭐⭐⭐ 音声AIや地域の話題も収録 |
| **国内AI動向** | ⭐⭐⭐ 源内と国産LLMを整理、旧情報が多い | ⭐⭐⭐⭐ 公式発表に基づく今週の動きが充実 | ⭐⭐⭐ 政府と企業に触れるが旧情報が中心 | ⭐⭐ 概略にとどまる | ⭐⭐⭐ 話題は多いが一部の根拠が不十分 |
| **読みやすさ** | ⭐⭐⭐⭐ 見出しと箇条書きが明快 | ⭐⭐⭐ 丁寧だが注記が多く冗長 | ⭐⭐⭐ 10項目でやや散漫、不自然な表現あり | ⭐⭐⭐⭐ 短くまとまり読みやすい | ⭐⭐⭐⭐ 構成は整うが誤記らしき箇所あり |
| **情報源の明示** | ⭐⭐ 自リポジトリの引用と旧記事の混在 | ⭐⭐⭐⭐ 確度と日付を明記、一部は省略出典 | ⭐⭐⭐ 一次リンクはあるが省略出典への依拠あり | ⭐⭐⭐⭐ 断定が控えめで大半にリンクあり | ⭐⭐ モデル名の不整合と根拠の弱い断定 |
| **ビジネス視点** | ⭐⭐⭐ 調達と安全面の影響に言及 | ⭐⭐⭐ 実務上の注意はあるが市場分析は少ない | ⭐⭐⭐ 企業活用とデータ保管に言及 | ⭐⭐ 示唆は短い一言が中心 | ⭐⭐⭐ 企業・地域の事例はあるが分析は浅い |

---

### 総評

今週は耐量子暗号への移行、源内と国産LLM、年末年始で新着が少ない中での旧情報の扱いが焦点でした。Haikuは日付と確度を明示する誠実さと国内の公式情報が強みですが、海外動向は薄めです。ローカル勢では、qwen3.6は網羅的ながら出典に難があり、ornithはHugging Face周辺の技術話題が豊富な一方で散漫です。museは簡潔で手堅いものの深さに欠け、qwen3.8は独自の話題が最も多い反面、未確認の断定が目立ちます。各記事を合わせて読むことで、話題の広がりと情報の確度の両方を補えます。

---

### 機械可読スコア

</div>

<div class="past-articles">
<h2>📚 過去の記事</h2>
<div class="past-articles-grid">

<div class="past-col">
<h3>🔬 モデル比較</h3>
<ul class="article-list compact">
  <li><a href="{{ site.baseurl }}/articles/compare/2027-0102">12/26〜1/2</a><span class="date">2027-01-02</span></li>
  <li><a href="{{ site.baseurl }}/articles/compare/2026-1226">12/19〜12/26</a><span class="date">2026-12-26</span></li>
  <li><a href="{{ site.baseurl }}/articles/compare/2026-1219">12/12〜12/19</a><span class="date">2026-12-19</span></li>
  <li><a href="{{ site.baseurl }}/articles/compare/2026-1212">12/5〜12/12</a><span class="date">2026-12-12</span></li>
  <li><a href="{{ site.baseurl }}/articles/compare/2026-1205">11/28〜12/5</a><span class="date">2026-12-05</span></li>
</ul>
<a href="{{ site.baseurl }}/articles/compare/" class="view-all">すべて見る →</a>
</div>

<div class="past-col">
<h3>🖥️ Ollama週次</h3>
<ul class="article-list compact">
  <li><a href="{{ site.baseurl }}/articles/weekly/2027-0102">12/26〜1/2</a><span class="date">2027-01-02</span></li>
  <li><a href="{{ site.baseurl }}/articles/weekly/2026-1226">12/19〜12/26</a><span class="date">2026-12-26</span></li>
  <li><a href="{{ site.baseurl }}/articles/weekly/2026-1219">12/12〜12/19</a><span class="date">2026-12-19</span></li>
  <li><a href="{{ site.baseurl }}/articles/weekly/2026-1212">12/5〜12/12</a><span class="date">2026-12-12</span></li>
  <li><a href="{{ site.baseurl }}/articles/weekly/2026-1205">11/28〜12/5</a><span class="date">2026-12-05</span></li>
</ul>
<a href="{{ site.baseurl }}/articles/weekly/" class="view-all">すべて見る →</a>
</div>

<div class="past-col">
<h3>⚡ Haiku週次</h3>
<ul class="article-list compact">
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2027-0102">12/26〜1/2</a><span class="date">2027-01-02</span></li>
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2026-1226">12/19〜12/26</a><span class="date">2026-12-26</span></li>
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2026-1219">12/12〜12/19</a><span class="date">2026-12-19</span></li>
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2026-1212">12/5〜12/12</a><span class="date">2026-12-12</span></li>
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2026-1205">11/28〜12/5</a><span class="date">2026-12-05</span></li>
</ul>
<a href="{{ site.baseurl }}/articles/haiku_weekly/" class="view-all">すべて見る →</a>
</div>

<div class="past-col">
<h3>📅 月次まとめ</h3>
<ul class="article-list compact">
  <li><a href="{{ site.baseurl }}/articles/monthly/2027-01">2027年1月</a><span class="date">2027-01</span></li>
  <li><a href="{{ site.baseurl }}/articles/monthly/2026-12">2026年12月</a><span class="date">2026-12</span></li>
  <li><a href="{{ site.baseurl }}/articles/monthly/2026-11">2026年11月</a><span class="date">2026-11</span></li>
  <li><a href="{{ site.baseurl }}/articles/monthly/2026-10">2026年10月</a><span class="date">2026-10</span></li>
  <li><a href="{{ site.baseurl }}/articles/monthly/2026-09">2026年9月</a><span class="date">2026-09</span></li>
</ul>
<a href="{{ site.baseurl }}/articles/monthly/" class="view-all">すべて見る →</a>
</div>

</div>
</div>
