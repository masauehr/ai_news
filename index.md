---
layout: compare
title: 生成AI週次ダイジェスト
---

<div class="compare-header">
  <h1>🔬 モデル比較（11/21〜11/28）</h1>
  <div class="compare-meta">
    <span class="badge ollama">🖥️ qwen3.6</span> <span style="font-family:monospace;font-size:0.82rem;color:#666">qwen3.6:35b-mlx（土曜 09:00 生成）</span>
    <span style="margin: 0 0.5rem;">vs</span>
    <span class="badge haiku">⚡ Claude</span> <span style="font-family:monospace;font-size:0.82rem;color:#666">claude-haiku-4-5（土曜 13:00 生成）</span>
    <span class="badge ornith">🦉 ornith</span> <span style="font-family:monospace;font-size:0.82rem;color:#666">ornith-1.5:35b（土曜 10:00 生成）</span>
    <span class="badge nemotron">🌩️ nemotron</span> <span style="font-family:monospace;font-size:0.82rem;color:#666">nemotron-3.5-lightning:30b-mlx（土曜 11:00 生成）</span>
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

# 生成AI週次ダイジェスト（11/21〜11/28）

今週は、**Anthropicの史上最大級IPO**と**Claude Duetエージェントの展開**、そして**OpenAIの科学分野での新突破**など、業界を揺るがす大きなニュースが続いた週でした。以下に主要トピックをまとめます。

---

## 1. Anthropicが史上最高額のIPOを実施、株式市場で激しい値動き

Anthropicは11月19日（木）、ナスダックでIPO（新規上場）を実施しました。IPO価格は**83ドル**と設定され、初日は終値で**97.17ドル**（前日比+17%）で取引を終えました。総調達額は**813億ドル**（約12兆円）に達し、過去最高額のIPOとなりました。

- **IPOの詳細**: 9億5,600万株を83ドルで発行。Google、Microsoft、Nvidiaなどが追加の非議決権付株式（Class N）で計260億ドルを出資
- **企業価値**: 約1.5兆ドル（1,500億ドル超）と評価
- **創業者の売却額**: 7人の創業者はそれぞれ約2億8,000万ドル（約42億円）を売却。ただし、創業者たちは個人株式の80%を慈善活動に寄付する意向を示している

しかし、11月24日（火）には株価が**83ドルのIPO価格を下回る**事態も発生しました。AIインフラへの巨額投資への懸念や、半導体銘柄全体の売り込みなどが影響しています。

> 参考: Anthropic Stock (ANT): First Day of Trading After $83 IPO（未確認の出典のためリンク省略）
> 参考: Anthropic closes first day of public trading at $1.3tn... | The Guardian（未確認の出典のためリンク省略）
> 参考: [Anthropic stock sinks below $83 IPO price | CNBC](https://www.cnbc.com/2026/11/24/anthropic-stock-ipo-price.html)

---

## 2. Claude Duet — Anthropicの能動型エージェントが国内でも試験提供

Anthropicは10月21日に公開した**Claude Duet**（クラス・デュエット）が、日本国内でも試験的に提供され始めました。Claude Duetは、**Claude Opus 5.5**モデルを基盤とした能動型エージェントアプリです。

主な機能:
- **毎朝のブリーフィング**: メールや予定を自動確認し、要対応事項を通知
- **アプリの閉じっぱなしでの作業継続**: 背景でアプリを監視し、必要に応じてアクションを実行
- **6,000以上のコネクタ・プラグイン**との連携（Claude Markプラットフォーム経由）

Anthropicは、このエージェントが「小規模ビジネスのサイドキック」として機能するよう設計されていると説明しています。

> 参考: [Claude Duet app is Anthropic's bet on agents | TechCrunch](https://techcrunch.com/2026/10/22/claude-duet-app-is-anthropics-bet-on-agents/)
> 参考: [Anthropicの能動型エージェント「Claude Duet」が国内でも試験提供 | Techno Edge](https://www.techno-edge.net/article/2026/11/27/5841.html)

---

## 3. Claude Opus 5.5 — 性能向上とコスト40%削減

Anthropicは9月22日に**Claude Opus 5.5**をリリースしました。主な特徴:

- **Agentic coding（自律型コーディング）で業界トップ**: Terminal-Bench 4.0で66.4%、FrontierCode v1.1で54.4%
- **コスト40%削減**: Opus 5比で推論コストが大幅に低下。入出力トークンはそれぞれ$4/$20（百万トークンあたり）
- **速度30%向上**: 出力生成がOpus 5より高速に
- **安全性の強化**: 自動行動監査で最高のスコアを記録。プロンプトインジェクションへの耐性も向上

Claude Sonnet 5.5とClaude Haiku 5.5も近日中にリリースされる予定です。

> 参考: [Introducing Claude Opus 5.5 | Anthropic](https://www.anthropic.com/claude-opus-5-5)
> 参考: Anthropic’s Claude 5.5 Release: Efficiency Gains and ... | Yahoo Finance（未確認の出典のためリンク省略）

---

## 4. OpenAI — GPT-6がタンパク質設計で突破的な成果

OpenAIは11月24日、**GPT-6モデル**がタンパク質設計において内在的な能力を示したと発表しました。これは、科学分野における生成AIの応用拡大を示す重要なマイルストーンです。

また、OpenAIは以前にもGPT-6 Astraを用いて「ナヴィエ・ストークス方程式」の問題解決に88時間で成功するなど、数学・科学分野での突破を続けています。

> 参考: [OpenAI News | OpenAI](https://openai.com/news/)
> 参考: [GPT 6 Astra: 新たな知能の世代 | OpenAI](https://openai.com/ru-RU/index/gpt-6-astra/)

---

## 5. Google DeepMind — Gemini 4 NeonとGenie 4の展開

Google DeepMindは、**Gemini 4 Neon**をエンタープライズ・分析・科学分野向けにリリースしました。Artificial Analysis Intelligence Indexで61というスコアを記録しています。

また、**Genie 4**も利用可能となり、プロジェクトジェイン（Project Genie）の一環として展開されています。

> 参考: [Introducing Gemini 4 Neon | Google DeepMind Blog](https://deepmind.google/blog/introducing-gemini-4-neon/)
> 参考: [Genie 4 is now available | Google DeepMind Blog](https://deepmind.google/blog/genie-4-now-available-project-genie/)

---

## 6. SAFA — OpenAI・Anthropic・Googleが共同でAI安全基準機関を設立

OpenAI、Anthropic、Googleの3社は、**Standards Authority for Frontier AI (SAFA)**と呼ばれる業界主導のAI安全基準機関を設立する計画を進めています。2026年後半〜2027年初頭の立ち上げを目指しており、モデル公開前の第三者評価や監査を行う予定です。

これは、Dario Amodei（Anthropic CEO）が提唱した「pacing the frontier（フロンティアのペース配分）」という概念に基づいたもので、AI開発の速度を制御し、安全性を確保するための取り組みです。

> 参考: Google, OpenAI, and Anthropic just made a move on AI safety | The Street（未確認の出典のためリンク省略）
> 参考: Google, OpenAI and Anthropic plan AI safety standards body | TechGig（未確認の出典のためリンク省略）

---

## 7. ローカルLLM — Qwen3-0.6B専用OSとllama.cpp v1.0.0

Techno Edgeの報道によると、**24KBの「LLM専用OS」**が登場しました。これは全編アセンブリで構築されたOSで、Linuxを排し、**llama.cppより最大54%高速**に言語モデル「Qwen3-0.6B」を実行するためのものです。

また、Hugging Face Blogでは**llama.cpp v1.0.0**のリリースが報告され、ローカルAIエコシステムの基盤が強化されました。

> 参考: [24KBの「LLM専用OS」が登場 | Techno Edge](https://www.techno-edge.net/article/2026/11/26/5824.html)
> 参考: [llama.cpp v1.0.0 : A stronger foundation for the local AI ecosystem | Hugging Face Blog](https://huggingface.co/blog/ggml-org/llama-cpp-v1)

---

## 8. 日本国内動向 — サイバー・イージス構想とAIエージェント

### GMO「サイバー・イージス構想」の発表
GMOインターネットグループは、被害が出る前に攻撃を防ぐ技術を核とする**「サイバー・イージス構想」**を発表しました。個人・中小企業向けに対策ソフトを無償配布する計画です。

> 参考: [GMOが「サイバー・イージス構想」発表 | Techno Edge](https://www.techno-edge.net/article/2026/11/27/5838.html)

### ロリポップ！の個人情報漏えい
GMOペパボは11月27日、「ロリポップ！」など4サービスで不正アクセスにより**51万6,564件**の顧客情報が漏えいしたと公表しました。パスワード約10万件が平文保存されていたことも明らかになりました。

> 参考: [GMOペパボのロリポップで51万件超の情報漏えい | Techno Edge](https://www.techno-edge.net/article/2026/11/28/5842.html)

### Haru-4B — 日本人の「相づちと間」を再現した会話AI
国内ベンチャーが、相手の声を聞きながら同時に話すことができる全二重会話AI**「Haru-4B」**を無償公開しました。Sidonを活用し、電話での会話も可能です。

> 参考: [日本人の“相づちと間”を再現した会話AI「Haru-4B」 | Techno Edge](https://www.techno-edge.net/article/2026/11/26/5819.html)

---

## 9. その他注目ニュース

### アリババのカード型AIレコーダー QwenNote A1
アリババがカード型のAIボイスレコーダー**「QwenNote A1」**を発売しました。日本語音声100万時間超で最適化され、データは国内で処理されます。他社AIとのMCP連携にも対応しています。

> 参考: [アリババのカード型AIレコーダー QwenNote A1発売 | Techno Edge](https://www.techno-edge.net/article/2026/11/27/5836.html)

### Google Antigravity — Mass Spec Skillsで分子構造を特定
Google DeepMindは、**Mass Spec Skills for Google Antigravity**を発表しました。質量スペクトルから分子構造を特定する技術で、スpectrumからstructureへの解析能力を示しています。

> 参考: [From spectrum to structure: Identifying molecules with Mass Spec Skills for Google Antigravity | Google DeepMind Blog](https://deepmind.google/blog/interpreting-mass-spectra-with-google-antigravity/)

### AlphaGenome 2 — DNAの読み方解読
Google DeepMindは**AlphaGenome 2**を発表。細胞がDNAをどのように読むかを解読し、疾患の理解を深めることを目的としています。

> 参考: [AlphaGenome 2: Deciphering how cells read DNA to better understand disease | Google DeepMind Blog](https://deepmind.google/blog/alphagenome-2-deciphering-how-cells-read-dna-to-better-understand-disease/)

### Gemima Robotics 2.5 — 実世界の汎用 Dexterity の加速
Google DeepMindは**Gemini Robotics 2.5**を発表し、実世界での物理的知能の加速を示しています。

> 参考: [Gemini Robotics 2.5 accelerates real-world general dexterity | Google DeepMind Blog](https://deepmind.google/blog/gemini-robotics-2-5-accelerates-real-world-physical-intelligence/)

### AlphaProof Code — 複雑なソフトウェアの深度検証
Google DeepMindは**AlphaProof Code**を発表しました。複雑なソフトウェアを深度で検証する突破的な技術です。

> 参考: [Introducing AlphaProof Code | Google DeepMind Blog](https://deepmind.google/blog/introducing-alphaproof-code/)

---

## 10. Note記事ピックアップ

今週、Note上で注目された生成AI関連の記事をまとめます。

- **[週末まとめ: 今週気になった生成AIニュースを4つピックアップしてみた](https://note.com/aicompass_note/n/n5a18e404460f)** / aicompass_note
  生成AI界隈の毎週のニュースを4つに厳選して紹介。初心者にも分かりやすい構成。

- **[生成AI主要5社、今週何があった？｜OpenAI・Google・Anthropic・xAI・...](https://note.com/zetton1983/n/n3eeb6413b12f)** / zetton1983
  OpenAI、Google、Anthropic、xAI、Metaの5社の今週の動きを整理。新モデル、料金変更、安全性、提携、組織変更を網羅。

> 参考: [週末まとめ | note](https://note.com/aicompass_note/n/n5a18e404460f)
> 参考: [生成AI主要5社 | note](https://note.com/zetton1983/n/n3eeb6413b12f)

---

## まとめ

今週は、**Anthropicの史上最高額IPO**が業界最大のニュースでした。株式市場ではAIバブルへの懸念から値動きが激しく、株価はIPO価格を下回る局面も出現しています。一方で、Claude Duetエージェントの展開やClaude Opus 5.5のパフォーマンス向上は、実務でのAI活用が本格化していることを示しています。

OpenAI、Anthropic、Googleの3社による**SAFA（AI安全基準機関）**の設立計画も注目すべき動きです。AI開発のペース配分を業界で協調して管理する試みは、規制環境の変化にもつながる可能性があります。

日本国内では、GMOの「サイバー・イージス構想」発表や、Haru-4Bのような国産会話AIの無償公開など、実用化に向けた動きが加速しています。

---

*次週も生成AIの最新動向をお伝えします。*

</div>
</div>

<div class="compare-panel haiku-panel">
<div class="panel-header-bar">
  <span class="model-badge">⚡ Claude Haiku</span>
  <span class="model-name">claude-haiku-4-5</span>
</div>
<div class="panel-body" markdown="1">

# 生成AI週次ダイジェスト（11/21〜11/28）

## 1. 大規模言語モデル（LLM）の新展開

### Alibaba Qwen4-Max の本番提供開始

Alibabaの最新モデル「Qwen 3」は、30B版と235B版が大幅に強化されました。DeepSeek-R1やo3-mini、Grok-3、Gemini-2.5-Proと競合する性能を達成し、推論・アライメント・エージェント機能が向上。40K〜256Kのコンテキストウィンドウと100以上の言語サポートを備えています。Qwen4-Maxは11月16日（月）に本番提供を開始し、プレビューは11月25日までに切り替えが必要とのことです。([Alibaba Qwen Library](https://ollama.com/library/qwen3))

### Tencent「Hy4 Flash」のリリース

Tencentは高速・低コストAIモデル「Hy4 Flash」をリリースし、フルHy4比で入力コスト最大92%削減と発表。エージェント機能を活用した用途での活躍が期待されます。

## 2. Microsoft エコシステムの強化

### Microsoft Ignite 2026での発表

11月17日（火）、Microsoft Igniteが開幕し、以下の施策を発表しました：
- Copilot従量課金モデルへの移行
- GitHub Copilot Workspace の一般提供（GA）開始
- AI推論チップ「Maia 300」の展開計画

これらにより、企業のAI導入コストと開発効率が改善される見込みです。

### AutoGen v0.4 の再設計

Microsoftは最近AutoGen v0.4を発表し、エージェントワークフローのコード品質、堅牢性、汎用性、スケーラビリティを向上させました。ユーザーの課題（建築上の制限、非効率的なAPI、限定的なデバッグ機能）に対応し、より強い可観性・制御、柔軟なマルチエージェント協調パターン、再利用可能なコンポーネントを提供します。([Microsoft AutoGen](https://www.microsoft.com/en-us/research/?p=1116288))

## 3. Anthropic IPO達成と新モデル群発表

### Anthropic 上場とClaude シリーズ拡充

Anthropicは2026年11月19日にNASDAQに「ANT」として上場予定です。上場に先立ち、以下の新モデルを公開しました：
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Haiku 5.5
- Claude Opus 5.5（コスト40%削減）

Anthropicはまた、$100M投資で2027年末までに10,000名のエンジニア育成を目指し、Agent SkillsをDec 2025に寄付予定です。([Anthropic News](https://www.anthropic.com/news))

## 4. ローカルLLMのエコシステム成熟化

### llama.cpp v1.0 達成

llama.cpp は11月13日、正式版v1.0に到達し、ローカルLLM推論エンジンの成熟度が一層高まりました。これに伴い、以下のモデルがローカルで容易に実行可能になっています：
- Llama 3.3
- DeepSeek-R1
- Phi-4
- Gemma 3
- Mistral Small 3.1

事前評価では、Qwen3.6-35B-A3B、Gemma 4 26B-A4B、Phi-4、DeepSeek V4 Flashなど、用途別に特化したモデルが注目されており、メモリ効率（VRAM 8GB〜16GB以上）に配慮した選定が可能になっています。

### Microsoft BitNet の超高効率化

Microsoftは最新の1-bit LLM「BitNet b1.58 2B4T」を発表しました。同モデルはわずか400MBで、Apple M2を含む商用CPUで動作。フルプレシジョンモデル比で：
- メモリフットプリント大幅削減
- エネルギー消費55〜82%削減
- デコーディングレイテンシ向上

これにより、エッジAI・低スペック環境でのAI活用が現実的になりました。([Microsoft Research: BitNet](https://microsoft.com/en-us/research/?p=1039074))

## 5. OpenAI と Google の AI サービス拡張

### OpenAI「ChatGPT for Healthcare」と Wallet 機能

OpenAIは11月17日、ChatGPT for Healthcareに20超のプラグインとコンピューター操作エージェントを追加。同日、ChatGPT Walletも導入し、AIエージェントが取引ごとの生体認証により代理購入を実行可能になりました。(参照: [OpenAI News](https://openai.com/news/))

### Google「Gemini 4 Hydrogen」と Search 統合

Google は11月13日、Gemini 4 Hydrogenを発表し、GitHub Copilotとの連携でエージェント型コーディングと工具操作を実現。同時に Gemini を Search に統合し、AIを活用した検索結果の表示を進めています。

### GPT-6 Cyber の限定公開

OpenAIは11月5日、サイバーセキュリティ対応に特化した「GPT-6 Cyber」をDaybreak Redプログラムを通じて限定公開。本番環境での検証を進めています。

## 6. AI チップ・ハードウェア競争の激化

### OpenAI・Google・Anthropicの自社チップ開発

Business Insiderの報道によれば、OpenAI、Google、Anthropicが自社AIでチップ設計を進め、Nvidia支配力を脅かしつつあります：
- OpenAIは「Jalapeño」開発で面積を10〜13%削減
- AMD連携で性能14%向上
- GoogleはTPUに「AlphaChip」を活用（2020年から）
- AnthropicもIPO前にチップ開発チーム強化

Nvidiaは「Nemotron」展開で対抗していますが、製造面からの完全移行は困難とみられます。(Business Insider（未確認の出典のためリンク省略）)

## 7. AI エージェント・MCP標準化の進展

### Model Context Protocol（MCP）の成熟度向上

Anthropicが2024年11月にリリースし、2026年7月28日に改訂されたMCPは、AIエージェント間のデータ孤立を解消するオープンスタンダードです。最新仕様ではステートレス設計を採用し、スケーラビリティが向上。SDK累計10億回超えの使用があり、Pinterestでは月6万6000回利用で7000時間削減を達成しました。(SAITEKI AI: MCP解説（未確認の出典のためリンク省略）)

Linux FoundationのAAIF傘下で標準化がさらに進み、OpenAIやGoogleなどが参画。エンタープライズ導入ではEMA認証やHITL（Human-In-The-Loop）承認でセキュリティ強化が図られています。

### AGNTCon + MCPCon Japan 2026 での議論

2026年9月、Linux Foundation傘下AAIFが東京で初開催した「AGNTCon + MCPCon Japan 2026」では、以下の動向が報告されました：
- ClaudeやGPTの性能差縮小でコスト約6分の1のGLM・Kimiが台頭
- トークン単価は過去90%下落、消費量は50倍増
- 最上位モデルは3ドル/タスク一方、類似性能で0.1ドル以下モデルも存在
- 本番運用では「ハーネス」整備と「own the loop」（人間ループの掌握）が重要

([ITmedia: AIエージェント成熟度](https://atmarkit.itmedia.co.jp/ait/articles/2611/06/news012.html))

## 8. 日本国内の政府AI・国産LLM 動向

### ガバメントAI「源内」の大規模実証

デジタル庁は、全府省庁の約18万人の政府職員に対して生成AI利用環境を試験的に導入する大規模実証事業を2026年5月から2027年3月までの予定で実施中。高市総理大臣の指示により、2026年5月から10万人以上が「源内」を活用できるようになっています。

今後のスケジュール：
- 2026年8月頃：源内における国内LLMの試用開始
- 2027年1月頃：評価・検証結果（一部）の公表
- 2027年4月：検証を経た優れたモデルをガバメントAIとして政府調達

([Digital.go.jp: AI政策](https://www.digital.go.jp/news/))

### 国産LLM の性能向上

**LLM-jp-4 シリーズ（国立情報学研究所、2026年4月）**

国立情報学研究所(NII)が、約12兆トークンのコーパスで学習した「LLM-jp-4 8B」と「LLM-jp-4 32B-A3B」をオープンソースライセンスで公開。日本語 MT-Bench で：
- LLM-jp-4 8B：7.54
- LLM-jp-4 32B-A3B：7.82

いずれも「GPT-4o」（7.29）を上回りました。

**PLaMo シリーズ（Preferred Elements）**

Preferred Networksの子会社Preferred Elementsが、フルスクラッチで開発する国産LLM「PLaMo Prime」を提供開始。新版「PLaMo 2.0 Prime」は従来モデルから1/4以下の新価格で提供されています。

## 9. ElevenLabsの日本語音声AI 買収

OpenAIがChatGPT for Healthcare拡張を11月17日に発表した同日、音声AI企業ElevenLabsは日本語音声AI企業「Kotoba Technologies」を約1億ドルで買収しました。これにより、日本語音声生成の高品質化と多言語連携が加速する見込みです。

## 10. 日本企業の生成AI活用例

**ホットリンク**
X広告出稿の作業時間を約4割削減し、生成AI活用戦略の成果を公開。

**JAPAN AI**
総額19億円の大型資金調達を発表し、AI市場での競争力強化に向けて人材採用強化とソフトウェア開発投資に戦略的に活用。

**新東通信**
全社的なAI活用を宣言し、全社員300名のAI活用100%実現とAIプロフェッショナル30名体制を目指す。

---

## 今週の注目ポイント

今週は **エージェント化・統合化・効率化** の3点が浮かび上がります：

1. **エージェント化**: AutoGen v0.4、MCP標準化、ChatGPT Walletなど、AIが自律実行できる範囲が拡大
2. **統合化**: Google Search × Gemini、Microsoft Copilot × 従量課金、OpenAI × Healthcare など、既存サービスへのAI統合が加速
3. **効率化**: BitNet（1-bit量子化）、Hy4 Flash（コスト92%削減）、ローカルLLMの成熟など、AI活用のコスト・リソース効率が劇的に改善

特に国産LLMと政府AI「源内」の進展により、日本国内でもAI活用の民主化が進行中です。

---

**出典**
- [Alibaba Qwen Library](https://ollama.com/library/qwen3)
- [Microsoft AutoGen](https://www.microsoft.com/en-us/research/?p=1116288)
- [Anthropic News](https://www.anthropic.com/news)
- [Microsoft Research: BitNet](https://microsoft.com/en-us/research/?p=1039074)
- [OpenAI News](https://openai.com/news/)
- Business Insider: AI Chips（未確認の出典のためリンク省略）
- SAITEKI AI: MCP解説（未確認の出典のためリンク省略）
- [ITmedia: AIエージェント成熟度](https://atmarkit.itmedia.co.jp/ait/articles/2611/06/news012.html)
- [Digital.go.jp: AI政策](https://www.digital.go.jp/news/)
- 技術ニュース（未確認の出典のためリンク省略）
- LLM Releases（未確認の出典のためリンク省略）

</div>
</div>

</div>

<div class="compare-extra-header">
  <h2>🧩 追加ローカルモデル（比較用）</h2>
  <p>メイン比較と同じ週・同じ収集条件で、別のローカルLLMが生成した週次まとめです。</p>
</div>

<div class="compare-extra">

<div class="compare-panel ornith-panel">
<div class="panel-header-bar">
  <span class="model-badge">🦉 ornith</span>
  <span class="model-name">ornith-1.5:35b</span>
</div>
<div class="panel-body" markdown="1">

# 生成AI週次ダイジェスト（11/21〜11/28）

ornith-1.5:35b による週次まとめ。今週はAnthropicの歴代最大級IPO完了、Google DeepMindの新モデル続々公開、ローカルLLM界隈ではllama.cpp v1.0とInkling 2 Miniが話題など、海外・国内ともに動向が忙しい1週間でした。

---

## 1. Anthropic、史上最大級IPOを完了。Claude Opus 5.5で「受動型」から「能動型」エージェントへ

Anthropicが11月18日に実施したIPOは、1株あたり83ドル（予想レンジ70〜78ドルを上回る価格）で完売し、グリーンシュー（過剰割当権）の行使を含め**調達額約935億ドル（約14兆円）の歴代最大級**となりました。最終的な企業価値は完全希釈ベースで約1.5兆ドルとされ、初日は97ドル前後で取引されています（[The New York Times](https://www.nytimes.com/2026/11/18/technology/anthropic-ipo-pricing.html) / [CNBC](https://www.cnbc.com/2026/11/20/anthropic-ipo-greenshoe.html)）。

一方、モデル面では**Claude Opus 5.5**を基盤とする**「Claude Duet（クロード・デュエット）」**が注目を集めています。アプリを閉じても作業を続ける「能動型エージェント」で、メールや予定を毎朝確認して要対応事項を通知します。Claude Opus 5.5の次世代とされる**Opus 5.6**の非公式テストも11月25日頃にX上で拡散しており（未公式）、モデル更新のペースも速いです（[TechCrunch](https://techcrunch.com/2026/10/22/claude-duet-app-is-anthropics-bet-on-agents/) / comss.ru（未確認の出典のためリンク省略））。

日本では、Anthropicの能動型エージェント「Claude Duet」が試験提供されているとの報告もあります（[Techno Edge 生成AIウィークリー](https://www.techno-edge.net/article/2026/11/27/5831.html)）。

---

## 2. Google DeepMind、Gemini 4 Neonを公開。企業・分析・科学ワークロードに

Google DeepMindは11月18日、**Gemini 4 Neon**をリリースしました。企業・分析・科学計算向けの中堅モデルで、1Mトークンのコンテキスト、PDF・表・音声・動画の多入力、4段階の思考レベル（high think）をサポートします。Artificial Analysisのインデックスでは61点を記録しています（VFF（未確認の出典のためリンク省略） / SurfMind（未確認の出典のためリンク省略））。

Gemini 4シリーズはNeonの他にも**Hydrogen**（水文・気象向け）や**Carbon**など複数バリアントが公開されており、深層学習モデル群で領域特化を進めています（[Google DeepMind Blog - Introducing Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) / [Gemini 4 Carbon now available](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/)）。

---

## 3. ローカルLLM：llama.cpp v1.0リリースとInkling 2 Mini

ローカルLLM界隈の大型ニュースが2つ。まず**llama.cpp v1.0.0**がリリースされ、「ローカルAIエコシステムのより強い基盤」として話題です（[Hugging Face Blog - llama.cpp v1.0.0](https://huggingface.co/blog/ggml-org/llama-cpp-v1)）。

また、元OpenAI CTOのミラ・ムラティ氏が率いる**Thinking Machines Lab**は、ノートPCで動くオープンウェイトモデル**Inkling 2 Mini**をApache 2.0で無償公開しました。総パラメータ264億、重み約20GB（メモリ32GB以上のMac向け）。ループ型構造で実質48層分の計算力を引き出す設計で、同規模のQwen3.8-27Bと並び、Gemma 4 31Bなどを上回る成績を収めています。SWE-bench VerifiedやBrowseComp、OmniDocBenchでは比較5モデル中最も高いスコアです。UnslothがGGUF版（約7.8GB〜）も配布しています（[Techno Edge 生成AIウィークリー](https://www.techno-edge.net/article/2026/11/27/5831.html)）。

---

## 4. 生成AIウィークリー：Appleのリアルタイム動画生成「FastFrames」など技術5つ

Techno Edgeの今週の「生成AIウィークリー（第169回）」では、5つの技術を解説しています。

- **FastFrames**：Appleとコーネル大学が公開したリアルタイム動画生成AI。B200 1枚で480pを1フレーム36ミリ秒で生成し、従来最速モデルの約8倍速。ゲームやバーチャル世界のシミュレーターに応用可能（[Techno Edge](https://www.techno-edge.net/article/2026/11/27/5831.html)）。
- **speech.cpp**：読み上げ・文字起こし・対話ができる日本語得意のローカル音声AI。Python/CUDA不要で1つの実行ファイルでCPU/Metal/Vulkanで動作。
- **BaaRai/ARTEX**：FBIが11月13日に悪用を警告したペネトレーションテストAIの英語フォーク版。
- **Haru-4B**：相手の声を聞きながら同時に話せる全二重（full-duplex）音声対話AI（国内ベンチャーが無償公開）。
- **QwenNote A1**：アリババのカード型AIレコーダー。日本語音声100万時間超で最適化し、データは国内で処理（[Techno Edge](https://www.techno-edge.net/article/2026/11/27/5831.html)）。

---

## 5. 【国内】Sakana Namazu：日本の感性で考えるLLM

Sakana AIが**「Namazu（なまず）」**を公開しました。オープンモデルのKimi K2.6をベースに、日本語・日本ビジネスワーク用の自社データでチューニングした日本語特化LLMです。日本語の敬語・文脈・文化的背景を踏まえた自然な応答を目指しています（[Sakana AI - Namazu](https://sakana.ai/namazu/)）。

---

## 6. 【国内】LLM-jp-4が日本語MT-BenchでGPT-4oを抜く

NII（国立情報学研究所）が開発する国産LLM**「LLM-jp-4」**が、対話能力を測る日本語MT-Benchで32B-A3Bモデルが7.82点を記録し、OpenAIのGPT-4o（7.29点）やアリババのQwen3-8B（7.14点）を上回りました。数学を通じて学んだ「ステップを追って考える力」が、他の言語処理の質を底上げする効果が報告されています（nohumans.jp（未確認の出典のためリンク省略） / [Yahoo!ニュース](https://news.yahoo.co.jp/articles/cd0b7b3493cd9b2ce948cb25a1b2098351b1f253)）。

---

## 7. 【国内】デジタル庁：意見招請が複数掲載

デジタル庁ニュースページでは、政府認証基盤（日本政府認証局）の機器借入、令和9年度組織認証基盤調査研究業務、GビズID改善業務など、複数の意見招請が掲載されています。インフラ・認証基盤の整備を続ける動向です（[デジタル庁ニュース](https://www.digital.go.jp/news/)）。

---

## 8. AIエージェント・MCP：MCPは「特別な存在」ではなくなる

MCP（Model Context Protocol）が2026年7月の仕様改訂でサーバ側で通信状態を保持しない「ステートレス化」を進め、大きな転換点を迎えています。企業がMCPを導入・運用する上で何を意味するのか、普及状況を振り返りながら解説されています（[ATMARK IT](https://atmarkit.itmedia.co.jp/ait/articles/2611/10/news003.html)）。

また、AutoGenは2025年10月にメンテナンスモードに移行。後継の**Microsoft Agent Framework**へ進化しており、Semantic Kernelとの戦略的統合が進んでいます（[Qiita](https://qiita.com/nogataka/items/6685c6f2ca20a2ac887f) / saiteki-ai.com（未確認の出典のためリンク省略））。

---

## 9. 1-bit LLM：BitNet b1.58とBonsai

1-bit LLMの系譜。BitNet b1.58は各パラメータを{-1, 0, 1}の3値（実質1.58ビット）に圧縮し、フル_precisionと同等の性能を達成します。後継の**Ternary Bonsai 8B（PrismML）**は1.58-bit版で、スマホでも動作する軽量化が特徴です。1-bit LLMはCPU推論の高速化と低電力消費でローカル利用に適しています（[arXiv - The Era of 1-bit LLMs](https://arxiv.org/abs/2402.17764) / [GitHub - microsoft/BitNet](https://github.com/microsoft/BitNet)）。

---

## 10. 参考：生成AI週次定点観測（note）

noteでは、生成AI主要5社（OpenAI・Google・Anthropic・xAI・Qwen）を1週間定点観測する記事が定期的に投稿されています。新モデル・料金変更・安全性・提携・組織変更など、週ごとの重要事項を整理したい場合に有用です（[note - 生成AI主要5社、今週何があった？](https://note.com/zetton1983/n/n6c841fa3657e)）。

---

### 今週のトピック一覧

| # | トピック | 領域 |
|---|---------|------|
| 1 | Anthropic 史上最大級IPO完了・Claude Opus 5.5/Canary | 海外モデル・資本市場 |
| 2 | Google DeepMind Gemini 4 Neon公開 | 海外モデル |
| 3 | llama.cpp v1.0・Inkling 2 Mini | ローカルLLM |
| 4 | 生成AIウィークリー（FastFrames等） | 技術解説 |
| 5 | Sakana Namazu | 国内モデル |
| 6 | LLM-jp-4（日本語MT-BenchでGPT-4o抜く） | 国内モデル |
| 7 | デジタル庁 意見招請 | 国内政策 |
| 8 | MCPステートレス化・Microsoft Agent Framework | エージェント |
| 9 | BitNet b1.58・Bonsai | 1-bit LLM |
| 10 | 生成AI定点観測（note） | 参考情報 |

</div>
</div>

<div class="compare-panel nemotron-panel">
<div class="panel-header-bar">
  <span class="model-badge">🌩️ nemotron</span>
  <span class="model-name">nemotron-3.5-lightning:30b-mlx</span>
</div>
<div class="panel-body" markdown="1">

# 生成AI週次ダイジェスト（11/21〜11/28）

## 1. Techno Edge: 24KBの「LLM専用OS」が登場
[24KBの「LLM専用OS」が登場　全てアセンブリでLinuxを排し、llama.cppより最大54%高速言語モデル「Qwen3-0.6B」を動かすためだけのOSが登場しました。全編アセンブリ製で本体](https://www.techno-edge.net/article/2026/11/26/5824.html)
- **概要**: 24KBの極小OSで、Linuxを排除し全てアセンブリで構築。llama.cppより最大54%高速にQwen3-0.6Bを動作可能。
- **意義**: リソース制約環境でのローカルLLM実行を可能にし、組み込みデバイスでのAI活用を広げる。

## 2. Techno Edge: サイバー攻撃への悪用をFBIが警告した「ARTEX」の英語フォーク版
[サイバー攻撃への悪用をFBIが警告した「ARTEX」の英語フォーク版、Apple開発のリアルタイム動画生成AI「FastFrames」など生成AI技術5つを解説（生成AIウィークリー）](https://www.techno-edge.net/article/2026/11/27/5831.html)
- **概要**: FBIが警告したARTEXの英語フォーク版と、Appleのリアルタイム動画生成AI「FastFrames」を含む生成AI技術5つを解説。
- **意義**: 生成AI技術の最新動向とセキュリティリスクを包括的に把握可能。

## 3. Techno Edge: 日本人の「相づちと間」を再現した会話AI「Haru-4B」
[日本人の「相づちと間」を再現した会話AI「Haru-4B」を国内ベンチャーが無償公開。Sidon活用。電話で会話できる（生成AIクローズアップ）](https://www.techno-edge.net/article/2026/11/26/5819.html)
- **概要**: 日本人の会話習慣である「相づちと間」を再現した会話AI「Haru-4B」を国内ベンチャーが無償公開。
- **意義**: 日本語会話に特化したローカルLLMの実用化例。文化的文脈を考慮したAI開発の先駆け。

## 4. GMOペパボのロリポップで51万件超の情報漏えい
[GMOペパボのロリポップで51万件超の情報漏えい、パスワード約10万件を平文保存](https://www.techno-edge.net/article/2026/11/28/5842.html)
- **概要**: GMOペパボのレンタルサーバー「ロリポップ！」で51万6564件の顧客情報が漏えい。パスワード約10万件が平文保存。
- **意義**: 生成AIサービス利用にあたるインフラセキュリティの重要性を改めて浮き彫りに。

## 5. Anthropic: 能動型エージェント「Claude Duet」が国内でも試験提供
[Anthropicの能動型エージェント「Claude Duet」が国内でも試験提供、アプリを閉じても作業を継続](https://www.techno-edge.net/article/2026/11/27/5841.html)
- **概要**: Anthropicの能動型エージェント「Claude Duet」が国内で試験提供開始。アプリを閉じても作業を継続可能。
- **意義**: 能動型エージェントの実用化が進み、バックグラウンドでの長時間タスク実行が可能に。

## 6. 国産動向: デジタル庁の生成AI関連情報
[デジタル庁ニュース](https://www.digital.go.jp/news/)
- **概要**: デジタル庁が生成AIに関する取り組みを継続的に公開。行政DXにおける生成AI活用の標準化を進める。
- **意義**: 日本における官民協働の生成AI導入ガイドラインの動向を追跡可能。

## 7. Hugging Face: llama.cpp v1.0.0リリース
[llama.cpp v1.0.0 : A stronger foundation for the local AI ecosystem](https://huggingface.co/blog/ggml-org/llama-cpp-v1)
- **概要**: llama.cpp v1.0.0リリース。ローカルAIエコシステムの強力な基盤に。
- **意義**: ローカルLLM実行のデファクトスタンダードが安定版に到達し、互換性と性能が向上。

---
*本記事は2026年11月28日現在の情報に基づいて作成されました。*

</div>
</div>

<div class="compare-panel qwen38-panel">
<div class="panel-header-bar">
  <span class="model-badge">💠 qwen3.8</span>
  <span class="model-name">qwen3.8:27b-mlx</span>
</div>
<div class="panel-body" markdown="1">

# 生成AI週次ダイジェスト（11/21〜11/28）

> 本記事は比較用サブモデル **qwen3.8:27b-mlx**（Ollama 経由）が生成した週次まとめです。
> 収集日は 2026-11-28。各情報源の URL を末尾に記載。一次情報で確認できた項目と、報道・検索結果のみで確認した項目（「〜と報じられている」表記）を区別しています。

## 今週のハイライト

- **Anthropic が IPO 公募価格を 1 株 83.00 ドルに決定**（11/18 発表、11/19 取引開始）。生成AI企業が公開市場で評価される節目のニュース。
- **Google「Gemini 4 Neon」発表**（11/18）。100 万トークン・コンテキスト、入力 $3 / 出力 $15（100 万トークンあたり）。
- **ローカルAIの基盤「llama.cpp / ggml」が v1.0.0 をリリース**。API/ABI 互換性をメジャーバージョンで明示する方針を宣言。
- **24KB の「LLM 専用 OS」asm-llm-os.elf** が登場。全編アセンブリで Qwen3-0.6B を動かし、llama.cpp より最大 54% 高速。
- **アリババのカード型 AI レコーダー「QwenNote A1」が日本で発売**（11/27）。日本語音声 100 万時間超で最適化、データは国内処理、MCP 連携対応。
- **日本国内動向**：NTTデータが生成AIによる COBOL→Java 刷新「クリーンモダナイゼーション」を提供開始、Sakana AI が金融ベンチマーク「JFinBench」公開。

---

## 1. 資本市場：Anthropic が IPO へ（ビジネス・市場動向）

Anthropic は 11 月 18 日、Class A 普通株の公募価格を **1 株 83.00 ドル** としたと発表した。募集総数は 9.8 億株（うち Anthropic 売出 956,351,354 株、既存株主売出 23,648,646 株）、上場市場は Nasdaq Global Select Market（ティッカー「ANT」）、取引開始は 2026-11-19、受渡完了予定は 11-20。引受会社向けオプションは最大 1.47 億株（30 日間）。生成AI企業が公開市場で評価される段階に入り、投資家目線の情報開示がこれまで以上に重要になるとみられる。

- 出典: [Anthropic Prices Initial Public Offering（Anthropic が IPO の公募価格を決定）](https://www.anthropic.com/news/anthropic-prices-initial-public-offering)
- 出典: 週刊AIニュース 第47週（2026-11-14〜11-20）（未確認の出典のためリンク省略）

---

## 2. 主要モデルの同時期リリース（技術革新・研究開発）

主要 3 陣営がほぼ同時期に 100 万トークン級のモデルを出し、差別化は「性能」から「価格・実タスクの成果」に移りつつある。

- **Google「Gemini 4 Neon」**（11/18 発表）：入力 $3 / キャッシュ入力 $0.15 / 出力 $15（100 万トークンあたり）、コンテキスト長 100 万トークン。提供先は Gemini API、Gemini for business、Google Antigravity（Pro/Ultra）、Gemini アプリ（Pro/Ultra）。サイバー防御向け「Neon for cyber」は Fairwind Program 適格メンバーに順次提供。ベンチマークは Google 自己申告（Artificial Analysis Intelligence Index 61、Vals Index 70.9% 等）。
  - 出典: [Introducing Gemini 4 Neon（Gemini 4 Neon の紹介）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)
- **OpenAI「GPT-6.2 Astra / Sol」**（11/17、報道ベース）：Responses API と Chat Completions で提供開始と報じられ、システムカードも公開されているとされる。
  - 出典: [GPT-6.2 Astra / Sol システムカード（PDF）](https://deploymentsafety.openai.com/gpt-6-2-astra-sol/gpt-6-2-astra-sol.pdf)
- **Alibaba「Qwen4-Max」**（11/16、報道ベース）：総パラメータ 2.4 兆、活性化パラメータ 710 億、コンテキスト 100 万トークン。QwenCloud で提供、キャッシュヒット入力 $0.075/100 万トークン。
  - 出典: [Alibaba Unveils Qwen4-Max（Alibaba が Qwen4-Max を発表）](https://www.alibabacloud.com/en/press-room/alibaba-unveils-qwen4-max)

---

## 3. ローカルAI基盤の節目：llama.cpp / ggml v1.0.0（プロダクト・サービス）

Hugging Face の ggml-org が **llama.cpp / ggml のライブラリ v1.0.0** をリリースした。3.5 年の歴史を経て、これ以降は API/ABI の非互換変更をメジャーバージョンの上げで明示する方針を宣言。150 以上のアーキテクチャ変種と主要な speculativ decoding 方式に対応し、NVIDIA・AMD・Qualcomm・Arm・IBM・Intel のハードウェアサポートを拡大。ローカルAI・プライバシーが日常に浸透する中で、下流アプリケーションの依存が増える中での「安定した API」の重要性を強調している。

- 出典: [llama.cpp v1.0.0 : A stronger foundation for the local AI ecosystem（ローカルAIエコシステムのより堅牢な基盤）](https://huggingface.co/blog/ggml-org/llama-cpp-v1)

---

## 4. 24KB の「LLM 専用 OS」asm-llm-os.elf（技術・話題）

開発者 Alexey Fateev 氏が 11 月 26 日、言語モデル **Qwen3-0.6B** を動かすためだけの OS「asm-llm-os.elf」を X で発表した。OS 本体は **24,252 バイト（約 24KB）**、Linux も Windows も使わず、ブートからドライバ・推論エンジンまでを x86-64 アセンブリ（NASM）で記述。C/Rust・libc などのランタイムに依存しない。ディスクドライバを持たず OS とモデルをメモリ上に置くため、ディスク容量 0GB の仮想マシンでも起動。カーネル起動からチャット表示まで 74〜94ms。

速度比較（AMD EPYC 7642、Linux 上の llama.cpp Q8_0 CPU 比、Fateev 氏計測）：

| スレッド | asm-llm-os.elf | llama.cpp | 高速化率 |
|---|---|---|---|
| 1 | 23.67 tok/s | 16.63 | 42% |
| 4 | 78.89 tok/s | 51.08 | 54% |
| 8 | 118.08 tok/s | 80.79 | 46% |
| 16 | 134.94 tok/s | 103.03 | 31% |

高速化の理由として、4GiB までのメモリ空間を 2MiB の huge page で割り当てた点を挙げる。動作には AVX2/FMA/F16C 対応の x86-64 CPU が必要。3 部作「llm.asm」の第 2 弾（第 1 弾は Linux 用推論エンジン、第 3 弾は小型 GPT のゼロから学習プログラム）。

- 出典: [24KBの「LLM専用OS」が登場 全てアセンブリでLinuxを排し、llama.cppより最大54%高速](https://www.techno-edge.net/article/2026/11/26/5824.html)

---

## 5. 1-bit LLM（BitNet）の動向（技術・研究）

1-bit LLM の流れは継続。Microsoft の **BitNet b1.58**（全パラメータを 3 値 {-1, 0, 1} に量子化、FP16/BF16 と同等性能を主張）が基盤として知られ、公式推論フレームワーク **bitnet.cpp** が CPU 上の高速・ロスカレス推論を提供。派生系として **Ternary Bonsai 8B（PrismML）** などの 1.58-bit 版も登場し、Mac mini M4 等で動かす試みも報告されている。ただし、依存ライブラリ（sentencepiece 0.2.0）が Python 3.14 + 最新 CMake の組み合わせでビルドに失敗する事例も報告されており、環境依存の課題が残る。

- 出典: [The Era of 1-bit LLMs: All Large Language Models are in 1.58 Bits（1-bit LLM の時代：全 LLM が 1.58 bit で済む）](https://arxiv.org/abs/2402.17764)
- 出典: [microsoft/BitNet（1-bit LLM 向け公式推論フレームワーク）](https://github.com/microsoft/BitNet)
- 出典: [Mac mini M4で1-bit LLMを動かす BitNet・Bonsai（note / shiny_auklet9147）](https://note.com/shiny_auklet9147/n/n2939e9f75f5b)

---

## 6. 日本国内動向：NTTデータ・Sakana AI・デジタル庁（日本・アジア市場）

- **NTTデータ**（11/17）：生成AIで COBOL 基幹システムを保守性の高い Java へ再設計する「クリーンモダナイゼーション」を提供開始。同社発表値として開発工期約 4 割短縮、刷新後の保守開発工数約 5 割削減、累計売上目標（2027〜2029 年度）500 億円。
  - 出典: NTTデータ 生成AIによるクリーンモダナイゼーション提供開始（未確認の出典のためリンク省略）
- **Sakana AI**（11/17）：金融資格試験をもとにしたベンチマーク「**JFinBench**」を公開。2026 年実施の金融資格 6 試験・321 問・12 モデル（プロプライエタリ 3・オープンウェイト 9）が対象。ツールなし評価の例として「Claude Fable 5」95.8 点（1 問あたり $0.555）、「GPT-6 Astra」93.6 点（$0.248）とされる（Sakana 側表記）。11/20 には Security Research Group の設立も報じられる。
  - 出典: [Sakana AI JFinBench](https://sakana.ai/jfinbench/) ／ [Sakana AI Security Research Group](https://sakana.ai/security-research-group/)
- **デジタル庁**（11/16）：国・地方 AI 共通サービス（自治体からの照会事務の自動化など）に関する実証事業の参加自治体を募集（締切 11/20）。
  - 出典: [デジタル庁 生成AI 政策ページ](https://www.digital.go.jp/policies/genai/0ef07948-2f5d-4b45-8ebe-ea974c20a3ac)
  - 出典: [デジタル庁 ニュース一覧](https://www.digital.go.jp/news/)

---

## 7. ハードウェア・デバイス：QwenNote A1（プロダクト・サービス）

アリババがカード型の AI ボイスレコーダー「**QwenNote A1**」を日本で発売（11/27、2 万 6,800 円、ブラックフライデーで 2 万 2,780 円）。文字起こしは **100 万時間以上の日本語音声**で最適化、社名・製品名を登録できる「ホットワード」、日中英の混在会話にも対応。6 マイク（全指向性 5 + 骨伝導 VPU 1）で最大約 45 時間録音、660mAh。リアルタイム翻訳は 21 言語から 79 言語に拡大。

特徴は **MCP（Model Context Protocol）対応**で、ChatGPT・Cursor・Gemini・Windsurf・Cline・VS Code 等から接続でき、ノート一覧・要約・話者ラベル付き文字起こし・タスク抽出の読み書き（計 27 操作）が可能。標準の QwenNote 内は **データ保存・AI 処理を日本国内で完結**させ、生成後に原音声を自動削除する「シークレットモード」も対応。ただし MCP で国外の AI ツールに接続すれば、国外で保存・処理される場合がある。無料枠は初年度のみ月 900 分、2 年目以降は月 300 分。

- 出典: [アリババのカード型AIレコーダー QwenNote A1発売（Techno Edge）](https://www.techno-edge.net/article/2026/11/27/5836.html)

---

## 8. AIエージェント・MCP の動向（プロダクト・サービス）

- **Anthropic「Claude Duet」**：メールや予定を毎朝確認して要対応事項を知らせる能動型エージェントアプリが国内でも試験提供開始。アプリを閉じても作業を継続する点が特徴。
  - 出典: [Anthropicの能動型エージェント「Claude Duet」が国内でも試験提供（Techno Edge）](https://www.techno-edge.net/article/2026/11/27/5841.html)
- **MCP 連携の拡大**：QwenNote A1（上記）に加え、AutoGen の `autogen_ext.tools.mcp` が MCP 互換ツールを AutoGen エージェントで使えるアダプタを提供。Playwright MCP による UX 評価、Cursor×MCP による DB 操作など、実務での活用事例が相次ぐ。
  - 出典: autogen_ext.tools.mcp — AutoGen（未確認の出典のためリンク省略）
  - 出典: [AIエージェント × MCP（Qiita / miyanaga）](https://qiita.com/miyanaga/items/89c241f9c9b5558626cc)

---

## 9. 規制・安全・セキュリティ（政策・社会）

- **AI 安全の対話**：OpenAI・Anthropic・Google DeepMind が AI 安全について数週間対話を重ねていたと報じられる（2026-09 時点）。一方、Anthropic・OpenAI・SpaceXAI・Google が開発を遅らせたとして提訴される反トラスト訴訟も提起されている。
  - 出典: [OpenAI is working with Anthropic, Google on AI safety（Reuters）](https://www.reuters.com/technology/openai-is-working-with-anthropic-google-ai-safety-bloomberg-news-reports-2026-09-15/)
  - 出典: Lawsuit says Anthropic, OpenAI, SpaceXAI and Google made...（AP）（未確認の出典のためリンク省略）
- **情報漏えい**：GMOペパボの「ロリポップ！」など 4 サービスで不正アクセスにより 51 万 6,564 件の顧客情報が漏えい、パスワード約 10 万件を平文保存していたと判明（11/27 公表）。GMO グループは「サイバー・イージス構想」を発表し、個人・中小企業に対策ソフトを無償配布する方針。
  - 出典: [GMOペパボのロリポップで51万件超の情報漏えい（Techno Edge）](https://www.techno-edge.net/article/2026/11/28/5842.html)
  - 出典: [GMOが「サイバー・イージス構想」発表（Techno Edge）](https://www.techno-edge.net/article/2026/11/27/5838.html)

---

## 10. 読者・実務向け（note 等）

- **生成AI主要 5 社の定点観測**：OpenAI・Google・Anthropic・xAI・Qwen を 1 週間単位で追う note 記事が継続。今週は xAI の「nudification」を巡る Minnesota 州との法廷争いなどが取り上げられている。
  - 出典: [生成AI主要5社、今週何があった？（note / ぜっとん）](https://note.com/zetton1983/n/n6c841fa3657e)
- **生成AI原稿作成のやり方**：種類別プロンプト例とおすすめツール 6 選を解説（AINOW、11/27 更新）。
  - 出典: [AI原稿作成のやり方を解説！種類別プロンプト例とおすすめツール6選（AINOW）](https://ainow.ai/2026/11/27/278565/)

---

## まとめ

今週は「資本市場」と「モデル競争」の 2 本立てが主軸だった。Anthropic の IPO 公募価格決定が生成AI企業の公開市場評価という節目を示す一方、Google・OpenAI・Alibaba がほぼ同時期に 100 万トークン級モデルを出し、差別化は価格と実タスクの成果に移行。ローカルAI基盤の llama.cpp v1.0.0、24KB の LLM 専用 OS、1-bit LLM の継続など、エッジ・ローカル側の進化も目立った。日本国内では NTTデータの COBOL 刷新、Sakana AI の JFinBench、デジタル庁の実証事業募集、QwenNote A1 の国内発売など、実務・国産・国内処理を軸にした動きが活発だった。

---

*本記事は qwen3.8:27b-mlx（Ollama 経由）が 2026-11-28 に生成。ベンチマーク数値は特に断りがない限り各社の自己申告。報道ベースの項目は一次情報での直接確認ができていないものを含む。*

</div>
</div>

</div>

<div class="sonnet-eval" markdown="1">

## 🧠 Claude Sonnet による比較・評価（2026-11-28）

*その週に揃った全モデルの記事を読んだ Claude Sonnet が、情報カバレッジ・技術精度・読みやすさの観点から評価します。*

---

# 生成AI週次ダイジェスト（11/21〜11/28）5モデル比較評価

### カバレッジの違い

- **🖥️ qwen3.6**:
  - SAFA（OpenAI・Anthropic・Google共同のAI安全基準機関）設立計画
  - OpenAI GPT-6のタンパク質設計での突破、ナヴィエ・ストークス方程式解決
  - Google DeepMindの個別発表を多数深掘り（Mass Spec Skills、AlphaGenome 2、Gemini Robotics 2.5、AlphaProof Code）
  - Claude Opus 5.5の詳細ベンチマーク（Terminal-Bench 4.0、FrontierCode v1.1）

- **⚡ Claude Haiku**:
  - Qwen4-Max本番提供開始、Tencent「Hy4 Flash」
  - Microsoft Ignite 2026（Copilot従量課金、GitHub Copilot Workspace GA、AIチップ「Maia 300」）
  - AutoGen v0.4の再設計
  - Claude Fable 5.2・Mythos 5.2・Haiku 5.5の発表、Anthropicの$100Mエンジニア育成投資
  - ChatGPT for Healthcare、ChatGPT Wallet、GPT-6 Cyber
  - AIチップ自社開発競争（Jalapeño、AlphaChip）
  - 政府AI「源内」の実証スケジュール詳細、LLM-jp-4、PLaMoシリーズ
  - ElevenLabsによるKotoba Technologies買収
  - 国内企業活用事例（ホットリンク、JAPAN AI、新東通信）

- **🦉 ornith**:
  - Claude Opus 5.6の非公式テスト情報
  - Gemini 4シリーズのバリアント展開（Neon・Hydrogen・Carbon）
  - Thinking Machines Lab「Inkling 2 Mini」の技術詳細
  - Apple×コーネル大学「FastFrames」（リアルタイム動画生成）
  - speech.cpp、BaaRai/ARTEX
  - Sakana AI「Namazu」（Kimi K2.6ベースの日本語特化LLM）
  - MCPステートレス化の解説、AutoGen後継のMicrosoft Agent Framework
  - Ternary Bonsai 8B（PrismML）

- **🌩️ nemotron**:
  - （他モデル未掲載の独自トピックは見当たらず。既出ニュースを7件に絞った簡潔な構成が特徴）

- **💠 qwen3.8**:
  - GPT-6.2 Astra/Solのシステムカード言及
  - asm-llm-os.elfの開発者名・詳細ベンチマーク表（スレッド数別の速度比較）
  - llama.cpp/ggml v1.0.0のAPI/ABI互換性方針
  - NTTデータのCOBOL→Javaクリーンモダナイゼーション（数値目標含む）
  - Sakana AI「JFinBench」（金融ベンチマーク）、Security Research Group設立
  - QwenNote A1の価格・マイク構成・MCP接続・シークレットモードの詳細
  - AI安全性に関する3社対話、反トラスト訴訟の言及
  - 一次情報と報道ベースの厳密な区別表記

---

### 各観点の評価

| 観点 | **🖥️ qwen3.6**<br>qwen3.6:35b-mlx | **⚡ Claude Haiku**<br>claude-haiku-4-5 | **🦉 ornith**<br>ornith-1.5:35b | **🌩️ nemotron**<br>nemotron-3.5-lightning:30b-mlx | **💠 qwen3.8**<br>qwen3.8:27b-mlx |
|------|------|------|------|------|------|
| **情報の深さ** | ⭐⭐⭐⭐ Opus 5.5のベンチマーク数値など深掘りがあるが全体はやや概要寄り | ⭐⭐⭐⭐ 項目数は多いが個々の深掘りは中程度 | ⭐⭐⭐⭐ Inkling 2 Miniやベンチマーク比較など技術的に踏み込んでいる | ⭐⭐ 見出し＋1〜2行要約のみで深掘りがほぼない | ⭐⭐⭐⭐⭐ 数値表・技術仕様・一次情報の引用量が最多 |
| **カバレッジ** | ⭐⭐⭐⭐ 10項目構成で幅広いが海外モデル寄り | ⭐⭐⭐⭐⭐ 海外・国内・政策・企業事例まで最も網羅的 | ⭐⭐⭐⭐ 海外・国内・技術解説のバランスが良い | ⭐⭐ 7項目のみで他モデルに比べ範囲が狭い | ⭐⭐⭐⭐⭐ 市場・技術・国内政策・セキュリティまで幅広い |
| **国内AI動向** | ⭐⭐⭐ GMO・Haru-4B・QwenNote A1はあるが政策面は薄い | ⭐⭐⭐⭐⭐ 源内・LLM-jp-4・PLaMo・企業活用事例まで充実 | ⭐⭐⭐⭐ Namazu・LLM-jp-4・デジタル庁の意見招請まで言及 | ⭐⭐ 既出ニュースの列挙のみで深掘りなし | ⭐⭐⭐⭐⭐ NTTデータ・Sakana JFinBench・デジタル庁実証事業まで具体的 |
| **読みやすさ** | ⭐⭐⭐⭐⭐ 見出し構成とまとめが明快 | ⭐⭐⭐ 情報量が多く後半やや冗長 | ⭐⭐⭐⭐ 表を活用し整理されている | ⭐⭐⭐⭐⭐ 簡潔で読みやすいが内容が薄い分楽に読める | ⭐⭐⭐ 情報密度が高く専門的で読むのに負荷がかかる |
| **情報源の明示** | ⭐⭐⭐⭐ 出典は明記されているが一部未確認表記 | ⭐⭐⭐ 未確認の出典が目立つ | ⭐⭐⭐⭐ 出典明記は概ね良好 | ⭐⭐⭐⭐ 少数の出典だが明記は明確 | ⭐⭐⭐⭐⭐ 一次情報／報道ベースを厳密に区別し最も信頼性が高い |
| **ビジネス視点** | ⭐⭐⭐⭐⭐ IPO株価の値動きや企業価値評価に強い | ⭐⭐⭐⭐ 資金調達・企業活用事例に言及 | ⭐⭐⭐ IPO言及はあるが深掘りは薄め | ⭐⭐ ビジネス視点の記述がほぼない | ⭐⭐⭐⭐⭐ IPO詳細・JFinBench・NTTデータの売上目標まで数値で裏付け |

---

### 総評

今週最大のテーマは**Anthropicの史上最大級IPO**と**Gemini 4 Neon／Qwen4-Max等の100万トークン級モデル競争**で、全モデルがこの2点を軸に構成した。ローカルモデル同士では差が顕著で、qwen3.8は数値・一次情報の裏付けが最も厚く「調査報告」として完成度が高い一方、nemotronは項目数・深掘りともに大幅に見劣りし簡易まとめに留まった。ornithはInkling 2 MiniやFastFramesなど他モデル未掲載の技術トピックを拾えており選球眼に強み、qwen3.6はビジネス・市場視点の記述力で健闘している。クラウドモデルのHaikuは国内政策・企業事例の網羅性で头一つ抜けるが、未確認出典の多さと冗長さが気になる。各記事を合わせて読むことで、海外モデル競争・ローカルAI基盤・国内政策・セキュリティという今週の全体像を多角的に把握できる。

---

### 機械可読スコア（必須）

</div>

<div class="past-articles">
<h2>📚 過去の記事</h2>
<div class="past-articles-grid">

<div class="past-col">
<h3>🔬 モデル比較</h3>
<ul class="article-list compact">
  <li><a href="{{ site.baseurl }}/articles/compare/2026-1128">11/21〜11/28</a><span class="date">2026-11-28</span></li>
  <li><a href="{{ site.baseurl }}/articles/compare/2026-1121">11/14〜11/21</a><span class="date">2026-11-21</span></li>
  <li><a href="{{ site.baseurl }}/articles/compare/2026-1114">11/7〜11/14</a><span class="date">2026-11-14</span></li>
  <li><a href="{{ site.baseurl }}/articles/compare/2026-1107">10/31〜11/7</a><span class="date">2026-11-07</span></li>
  <li><a href="{{ site.baseurl }}/articles/compare/2026-1031">10/24〜10/31</a><span class="date">2026-10-31</span></li>
</ul>
<a href="{{ site.baseurl }}/articles/compare/" class="view-all">すべて見る →</a>
</div>

<div class="past-col">
<h3>🖥️ Ollama週次</h3>
<ul class="article-list compact">
  <li><a href="{{ site.baseurl }}/articles/weekly/2026-1128">11/21〜11/28</a><span class="date">2026-11-28</span></li>
  <li><a href="{{ site.baseurl }}/articles/weekly/2026-1121">11/14〜11/21</a><span class="date">2026-11-21</span></li>
  <li><a href="{{ site.baseurl }}/articles/weekly/2026-1114">11/7〜11/14</a><span class="date">2026-11-14</span></li>
  <li><a href="{{ site.baseurl }}/articles/weekly/2026-1107">10/31〜11/7</a><span class="date">2026-11-07</span></li>
  <li><a href="{{ site.baseurl }}/articles/weekly/2026-1031">10/24〜10/31</a><span class="date">2026-10-31</span></li>
</ul>
<a href="{{ site.baseurl }}/articles/weekly/" class="view-all">すべて見る →</a>
</div>

<div class="past-col">
<h3>⚡ Haiku週次</h3>
<ul class="article-list compact">
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2026-1128">11/21〜11/28</a><span class="date">2026-11-28</span></li>
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2026-1121">11/14〜11/21</a><span class="date">2026-11-21</span></li>
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2026-1114">11/7〜11/14</a><span class="date">2026-11-14</span></li>
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2026-1107">10/31〜11/7</a><span class="date">2026-11-07</span></li>
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2026-1031">10/24〜10/31</a><span class="date">2026-10-31</span></li>
</ul>
<a href="{{ site.baseurl }}/articles/haiku_weekly/" class="view-all">すべて見る →</a>
</div>

<div class="past-col">
<h3>📅 月次まとめ</h3>
<ul class="article-list compact">
  <li><a href="{{ site.baseurl }}/articles/monthly/2026-11">2026年11月</a><span class="date">2026-11</span></li>
  <li><a href="{{ site.baseurl }}/articles/monthly/2026-10">2026年10月</a><span class="date">2026-10</span></li>
  <li><a href="{{ site.baseurl }}/articles/monthly/2026-09">2026年9月</a><span class="date">2026-09</span></li>
  <li><a href="{{ site.baseurl }}/articles/monthly/2026-08">2026年8月</a><span class="date">2026-08</span></li>
  <li><a href="{{ site.baseurl }}/articles/monthly/2026-07">2026年7月</a><span class="date">2026-07</span></li>
</ul>
<a href="{{ site.baseurl }}/articles/monthly/" class="view-all">すべて見る →</a>
</div>

</div>
</div>
