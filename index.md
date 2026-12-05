---
layout: compare
title: 生成AI週次ダイジェスト
---

<div class="compare-header">
  <h1>🔬 モデル比較（11/28〜12/5）</h1>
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

# 生成AI週次ダイジェスト（11/28〜12/5）

今週は、米テック大手による耐量子暗号への共同移行呼びかけや、Google DeepMindによる複数の新モデル・ツール公開が注目されました。また、アリババのQwen4やMiniMax M4など、ローカル推論に強い大規模オープンモデルの動向も活発です。日本国内では、デジタル庁のAI関連会議開催や楽天証券の情報漏えい事件などが報じられています。

---

## 1. OpenAI, Anthropic, Googleなどが耐量子暗号への移行を共同声明で要請

米国の主要テック企業（OpenAI, Anthropic, Microsoft, Google, Apple, Amazonなど）が、AIの進歩によって現在の暗号技術が脅かされる可能性を受け、耐量子暗号（Post-Quantum Cryptography: PQC）への早期移行を呼びかける共同声明を発表しました。

*   **背景**: AIによる「発見」や計算能力の向上により、従来の公開鍵暗号が破られるリスクが高まっていること。
*   **内容**: 政府や企業に対し、PQCへの移行を加速させるよう要請。
*   **出典**: The Guardian（未確認の出典のためリンク省略）, AP News（未確認の出典のためリンク省略）

> **解説**: AIセキュリティの文脈では、モデルの安全性だけでなく、基盤となる暗号技術の将来性も重要視されています。量子コンピュータの実用化に備えた準備が、業界全体で加速しています。

---

## 2. Google DeepMind: Gemini 4 Neon, Gemini 4 Live, Genie 4 など新モデル・ツールを相次いで公開

Google DeepMindは今週、複数の重要なモデルとツールを公開しました。

*   **Gemini 4 Neon**: 新たなGeminiシリーズのモデルとして公開。
*   **Gemini 4 Live & Gemini 4 Live Translate**: リアルタイム音声対話とその翻訳機能を提供する新サービス。
*   **Genie 4**: プロジェクト「Genie」の一環として、ゲームやインタラクティブな環境生成を強化したモデルが利用可能に。
*   **CellGemma**: 細胞の反応を予測し、がん研究の加速を目指すAIモデル。
*   **Google Antigravity**: 科学データのカキュレーションと引用検証を高精度に行うツール。

出典: [Google DeepMind Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/), [DeepMind Blog](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)

---

## 3. Anthropic: IPO完了とAI for Scienceの拡大、耐量子暗号声明への参加

Anthropicは、IPO（株式公開）が完了し、その直後に複数の重要な発表を行いました。

*   **IPO Close**: 株式公開が正式に完了。
*   **AI for Science**: 基礎研究機関との連携を拡大し、科学分野でのAI活用を推進。
*   **耐量子暗号声明**: OpenAIらと共にPQCへの移行を呼びかける共同声明に参加。

出典: [Anthropic News](https://www.anthropic.com/news/announcements), [Anthropic Joint Statement](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)

---

## 4. ローカルLLM動向: Alibaba Qwen4-35B-A3B と MiniMax M4 の公開

ローカル推論向けの大規模オープンモデルの動向が活発です。

*   **Alibaba Qwen4-35B-A3B**: アリババのQwenチームが公開したオープンウェイトモデル。100万トークンのコンテキスト長に対応し、4ビット量子化版は約33GBで動作可能。ローカルでのエージェントワークフローに適している。
    *   出典: [Techno Edge](https://www.techno-edge.net/article/2026/12/04/5912.html), [Hugging Face Blog (LiteRT-LM)](https://huggingface.co/blog/litert-community/qwen4-in-litertlm)
*   **MiniMax M4**: 中国のMiniMaxが発表した総パラメータ数2兆7400億のパラダイムシフトモデル。メモリ不足を設計で補い、中国製チップでも稼働可能。Forge V2.0というRLシステム背後にある技術も公開された。
    *   出典: [Techno Edge](https://www.techno-edge.net/article/2026/12/04/5911.html), [Hugging Face Blog (Forge V2.0)](https://huggingface.co/blog/MiniMaxAI/forge-v2)

---

## 5. AIエージェント動向: Anthropic Addy Osmani氏とAWS Ops Agentの進化

*   **Anthropic Addy Osmani氏**: 「AIエージェントの限界を決めるのは『頼む側の野心』」と説く。10倍の目標設定と検証の重要性を強調。
    *   出典: [Techno Edge](https://www.techno-edge.net/article/2026/12/04/5897.html)
*   **AWS Ops Agent**: AWSが運用AIエージェント「AWS DevOps Agent」を進化させ、障害発生前にコード変更を停止する機能などを追加。復旧作業は人間の承認を得て行うなど、安全な自動化を推進。
    *   出典: [Techno Edge](https://www.techno-edge.net/article/2026/12/04/5907.html)

---

## 6. Google Pillowfort: ブラウザ上で2D・3Dゲームを作成するAIツール公開

Google Labsが、ブラウザ上で2D・3Dゲームを制作する実験的AIツール「Pillowfort」を公開。日本でも提供開始されました。画面に丸を描くなどの直感的な操作で修正を指示できるのが特徴です。

*   出典: [Techno Edge](https://www.techno-edge.net/article/2026/12/04/5894.html)

---

## 7. 日本国内動向: デジタル庁、楽天証券情報漏えい、富岳不正アクセス

*   **デジタル庁**: 「AI・デジタル改革推進専門調査会（第2回）」を開催。古川大臣の記者会見動画も公開されています。
    *   出典: [デジタル庁ニュース](https://www.digital.go.jp/news/)
*   **楽天証券**: 検証環境に置いた未加工の本番データへのWAF設定漏れを突かれ、SQLインジェクションで侵入された情報漏えい事件。個人情報最大9万1364件が漏えいの恐れ。
    *   出典: [Techno Edge](https://www.techno-edge.net/article/2026/12/04/5908.html)
*   **富岳不正アクセス**: 理研が文科省に報告。侵入の原因は脆弱性ではなく「設定の組み合わせ」であることが判明。
    *   出典: [Techno Edge](https://www.techno-edge.net/article/2026/12/04/5906.html)

---

## 8. その他注目ニュース

*   **HTC VIVEE (バイビー)**: HTCが手のひらサイズのAIコンパニオン製品「VIVEE」を発売。たまごっち系AIパートナーとして会話を楽しむことを目的としている。
    *   出典: [Techno Edge](https://www.techno-edge.net/article/2026/12/04/5910.html)
*   **Even G2**: スマートグラス Even G2 が Meta の Muse や Grok Bot に対応。Museメガネとして使用可能に。
    *   出典: [Techno Edge](https://www.techno-edge.net/article/2026/12/04/5909.html)
*   **未来の先取り展2026**: LABの成果展「未来の先取り展2026」が開催。生成AIで作られた作品の数々が展示。
    *   出典: [Techno Edge](https://www.techno-edge.net/article/2026/12/04/5902.html)

---

*今週のまとめは以上です。来週も生成AIの動向をウォッチしていきます。*

</div>
</div>

<div class="compare-panel haiku-panel">
<div class="panel-header-bar">
  <span class="model-badge">⚡ Claude Haiku</span>
  <span class="model-name">claude-haiku-4-5</span>
</div>
<div class="panel-body" markdown="1">

# 生成AI週次ダイジェスト（11/28〜12/5）

## 1. 日本政府のガバメントAI「源内」、国産LLM統合で18万人の公務員向けに展開

デジタル庁が展開する政府向け生成AI利用環境「源内」が本格化し、2026年度中には約18万人の政府職員が利用可能になる見通しです。選定されたモデルには、NTTデータの「tsuzumi 2」、カスタマークラウドの「CC Gov-LLM」、KDDI・ELYZA共同の「Llama-3.1-ELYZA-JP-70B」、ソフトバンクの「Sarashina2 mini」、NEC の「cotomi v3」、富士通の「Takane 32B」、Preferred Networks の「PLaMo 2.0 Prime」が含まれています。

参照：[デジタル庁 - ガバメントAI「源内」](https://www.digital.go.jp/policies/genai)

## 2. 国産LLM「LLM-jp-4」が大規模言語モデルで海外勢に対抗

国立情報学研究所（NII）の研究開発コミュニティ「LLM-jp」が、約86億パラメータの「LLM-jp-4 8B」と約320億パラメータのMoEモデル「LLM-jp-4 32B-A3B」を公開しました。約12兆トークンで訓練されており、複数の標準ベンチマークでGPT-4o・Qwen3-8B を上回る性能を実現しています。また、Preferred Elements の「PLaMo Prime」（12月2日より提供開始）も注目で、従来モデルから1/4以下の価格を実現しています。

参照：[LLM-jp リリース](https://llm-jp.nii.ac.jp/release/)

## 3. グローバル大型モデルラッシュ続く：Qwen4、MedGemma 2、Devinが780億ドル評価

12月3〜4日にかけて、複数の大型言語モデルが発表されました。Alibaba が「Qwen4-35B-A3B」を公開し、Google は医療向け「MedGemma 2」（26B/E4B）をリリース。Cognition は自動プログラミングエージェント「Devin」で780億ドルの企業評価額・30億ドル超の調達を発表し、AI エージェント領域での投資熱が高まっています。その他、Salesforce が「SOV-Omni-1-Mini」（31B）、AI2 が「Molmo 3」（4B/8B）をリリースするなど、オープンモデルの層厚化が続いています。

## 4. 1-bit LLM「BitNet b1.58」が実用段階へ：推論速度2倍以上高速化

Microsoft Research が推進する1-bit LLM「BitNet b1.58 2B4T」が、4兆トークンでの訓練を完了しました。全パラメータを{-1, 0, 1}の3値で表現し、FP16/BF16 と同等のperplexity（9.91）を達成しながら、推論速度は2.37倍～6.17倍高速化（x86 CPU）、メモリ使用量は3.55倍削減を実現。CPU単独推論での実用化が進展しており、エッジAI や低消費電力推論の新時代到来を示唆しています。

参照：[BitNet b1.58 Technical Report](https://arxiv.org/html/2504.12285v1)

## 5. AutoGen v0.4 リリース、マルチエージェント開発が標準化へ

Microsoft が「AutoGen v0.4」をリリースし、非同期イベント駆動アーキテクチャを採用した完全な再設計を実施。同時に AutoGen は メンテナンスモードへ移行し、企業向けには「Microsoft Agent Framework（MAF）」が後継として位置づけられました。MAF は マルチプロバイダーモデルサポート、MCP 経由のクロスランタイム相互運用性を提供し、エージェント開発の業界標準化が加速しています。

参照：[AutoGen v0.4 Announcement](https://www.microsoft.com/en-us/research/?p=1116288)

## 6. 日本企業の生成AI活用率が50%近くに到達、実装が本格化

総務省の2025年7月調査によると、生成AIについて「活用・利用する方針を策定している」と回答した日本企業の割合が49.7%に達し、前年度の42.7% から大幅に上昇。大手企業では新東通信が全社的AI活用を宣言し、全社員300名のAI活用100%実現を目指しています。また、ミエルカSEO が「LLMモニタリング」機能を追加し、ChatGPT・Gemini での自社露出を可視化できるようになるなど、実装フェーズへの移行が顕著です。

## 7. ローカルLLM 環境の進化加速：Ollama 0.40.14 とクラウド連携強化

Ollama がv0.40.14 をリリースし、クラウドモデル連携（Claude Code・ChatGPT）の安定性向上、OpenAI互換エンドポイントの挙動改善、Apple Silicon向けMLXエンジンの性能強化を実施。同時に、Ollama は Qwen3.5、Qwen4、GLM-4.7-Flash などの新モデルに対応し、ローカル実行環境と API 連携のハイブリッド利用が定着しています。

## 8. MCP（Model Context Protocol）が業界標準化：OpenAI・Microsoft が対応宣言

OpenAI が Responses API に MCP を統合し、2025年5月には Microsoft が Windows 11 へのネイティブMCP サポートを発表。Model Context Protocol がAIエージェントと外部ツール連携の標準プロトコルとしての地位を確立し、AIエージェント開発の本格化を後押ししています。

## 9. 医療AI・法律AI で日本発モデルが高精度を実現

Sakana AI の「Namazu」がアイリス株式会の医師向け検索ツール「Evidence Finder」に採用され、PubMed から文献を自動検索・検証する機能を提供。第119回（2025年2月）で正解率96.8%、第120回（2026年2月）で96.4% を記録し、医療現場での信頼性が実証されています。

参照：[Sakana AI - Namazu](https://sakana.ai/namazu/)

## 10. 量子耐性暗号への急速な移行が課題に：NSA・AI企業が警告

Anthropic・Microsoft・OpenAI・Amazon・Apple・Cloudflare・Google・Oracle が NSA 警告に応じて、AI 技術による暗号脅威への対応を加速。量子耐性暗号への移行期限を2030年末・2031年1月1日と設定し、業界全体の対応が進行中です。

---

**記事作成日**: 2026年12月5日  
**対象期間**: 2026年11月28日～12月5日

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

# 生成AI週次ダイジェスト（11/28〜12/5）

 ornith-1.5:35b（Ollama）による週次まとめ。今週は中国モデルのローカル公開が活発な週でした。Anthropic IPO の完了、耐量子暗号への共同声明、富岳・楽天証券のセキュリティ事案など、日本関連ニュースも充実しています。

---

## 1. アリババ Qwen4-35B-A3B：100万トークン対応のローカル向けMoEモデルを公開

アリババの Qwen チームが、12月4日にオープンウェイト（Apache-2.0）のマルチモーダルモデル **Qwen4-35B-A3B** を Hugging Face で公開しました。総パラメータ 350億（うち活性 30億）の MoE 構成で、コンテキスト長は約100万トークン（1,048,576）です。

特徴的なのは長文処理能力で、40層のうち4層に Gated DeltaNet（線形記憶）を、残りの1層に Qwen Sparse Attention を採用したハイブリッド設計です。旗艦の Qwen4-Max と同じ学習手法で構築されたとのこと。

ローカルでの利用にも配慮が施されています。

- llama.cpp・MLX・transformers・vLLM・SGLang を公開初日から対応
- 量子化版（GGUF）を 4bit（32.9GB）/ 8bit（49GB）/ 2bit（27.9GB）で配布
- Apple シリコン搭載 Mac でも動作（M5 で 4bit 版、MTP 有効時に生成速度 22% 向上）

深層推論（thinking）は xhigh/high/low/off の 4 段階切り替え可能。Q チームは「エージェント作業では思考を浅くしすぎると失敗ややり直しが増える」と注意喚起しています。

出典: [Techno Edge — アリババがローカルで動くオープンウェイトモデル「Qwen4-35B-A3B」公開](https://www.techno-edge.net/article/2026/12/04/5912.html)

---

## 2. MiniMax M4：2兆7400億パラメータの超大規模モデル。中国製チップで稼働

中国の MiniMax が総パラメータ 2兆7400億（活性 660億）のマルチモーダルモデル **MiniMax M4** を発表しました。文脈長 100万トークン、API 料金は入力 $0.80 / 出力 $3.10（100万トークンあたり）と、フラッグシップ級の競争力ある価格を設定しています。

設計上の最大の挑戦は HBM（広帯域メモリ）容量でした。M4 は新しい注意機構「MSA2」で 1 トークンあたりの KV キャッシュを従来の 4 分の 1 に削減し、「MFlashKV」で SSD に退避することで、**ファーウェイ 950DT 上で NVIDIA GB300 の Kimi K3.1 を上回る処理量**を記録したと主張しています。

学習では計算量の 20% を強化学習に投入し、28 分野の専門モデルを個別訓練した上で統合。24時間でゼロからデスクトップブラウザを開発させるデモ（約12万行の Rust、Acid3 100点）も公開されています。

なお、サイバーセキュリティ関連の一部能力は一般公開版で弱められ、研究機関向けに専用版を別途提供します。重みは安全性評価完了後に公開する方針です。

出典: [Techno Edge — MiniMax、2兆7400億パラメータの「M4」を発表](https://www.techno-edge.net/article/2026/12/04/5911.html)

---

## 3. 米テック大手9社、耐量子暗号への早期移行を共同声明

Anthropic・OpenAI・Google・Amazon・Apple・Cloudflare・Microsoft・Oracle、そして Meta が加わり9社が名を連ねる形で、**耐量子暗号（PQC）への移行を急ぐ** 共同声明が発表されました（12月2日、米国時間）。

背景には、米政府（ONCD・NSA・CISA）が同日に出した声明があります。AI フロンティアモデルが数学の未解決問題の一部を解く能力を示し、現行の RSA や楕円曲線暗号の安全性に影響する「発見」が開示されたとします。ただし「即時かつ広範な脅威」ではないとも評価しています。

特に注目が **Cloudflare** の動きです。同社は全製品・社内インフラの完全な PQC 化目標を 2029 年から **2027 年へ 2 年前倒し** すると発表。ブラウザーから Cloudflare への接続の 73% はすでに耐量子暗号を利用済みです。

日本の企業・組織にとっても、自社の暗号利用地点の棚卸しを先送りする理由は薄れたと言えるでしょう。

出典: [Techno Edge — AnthropicやOpenAIなど米テック大手、耐量子暗号への移行急ぐよう共同声明](https://www.techno-edge.net/article/2026/12/04/5896.html)

---

## 4. Addy Osmani（Anthropic）の論考「野心がエージェントのボトルネック」

Anthropic の Claude Code 開発に携わる Addy Osmani 氏が、AI エージェントに関する長文の論考を X で公開しました。日本時間 12月2日投稿、12月4日時点で約334万回の表示に達しています。

主張は2つ。

1. **AI エージェントに任せる仕事の大きさは、人間の側が小さく見積もりすぎている**
2. **目標を大きくしたときの実害となるのは、作る工程ではなく、確かめる・決める・やめる工程**

氏は蒸気機関から電動モーターへの動力転換でも、工場の配置を変えなければ生産性は伸びなかった歴史（ポール・デービッドの議論）を引き合いに、「90日かかる開発を30日にする」だけでは「古い工場に新しいモーターを載せた状態」に過ぎないと指摘します。

処方は「手順を細かく指示するのをやめ、大きなゴール・制約・完了の定義を渡す」こと。そして目標は「10倍の生産」ではなく **「10倍の検証済み生産」** だと説きます。検証には「正しいか確かめる」「出荷に値するか決める」「値ないものを打ち切る」の3仕事が含まれます。

倍率ごとにボトルネックが変わるとし、2倍は「道具→レビューへ」、5倍は「進め方→調整へ」、10倍は「検証へ」、100倍は「意思決定へ」と整理。開発チーム向けには「見積もりを30で割る演習」やリポジトリに「IMPOSSIBLE.md」を置く習慣も提案しています。

出典: [Techno Edge — AIエージェントの限界を決めるのは「頼む側の野心」](https://www.techno-edge.net/article/2026/12/04/5897.html)

---

## 5. Google Labs「Pillowfort」：ブラウザで2D・3Dゲームを作るAIツール、日本でも提供開始

Google が12月3日に公開した実験的ツール **Pillowfort** は、Gemini 4 ファミリーのモデルを基盤に、ブラウザ上で 2D・3D ゲームを制作・共有できるものです。対象国は米国・インド・日本・メキシコ・ナイリアリア・パキスタン・フィリピンの7か国で、日本は初期から対象です。

使い方は多彩で、出発点を「アイデアの文章」「手描きのスケッチ」「ほかの公開ゲーム」から選択。動作中のゲームを一時停止し、画面の該当箇所を丸で囲む・線を描く・コメントを残すといった操作で変更箇所を直接指示できます。

完成したゲームはブラウザで遊べるリンクとして共有でき、受け取った側がリミックス（改変）したり、プロジェクト全体を ZIP として書き出したりできます。アップロードした素材を学習に使用しないことも明記されています。

出典: [Techno Edge — Googleがブラウザで2D・3Dゲームを作るAIツール「Pillowfort」公開](https://www.techno-edge.net/article/2026/12/04/5894.html)

---

## 6. AWS Ops Agent が DevOps Agent から進化。「変更前に止める」運用エージェント

AWS が本番システムの運用を支援する AI エージェント「AWS DevOps Agent」を **「AWS Ops Agent」へ発展** させたと発表（12月2日、米国時間）。AWS ジャパンが日本語訳を公開しています。

土台は「プロダクション・インテリジェンス」と呼ぶ知識で、監視ツール・コードリポジトリ・CI/CD パイプライン・インシデント管理システムのデータを関連付け、アプリケーションの構成や依存関係、過去の調査結果をメモリとして保存します。今回、利用者が手順書や障害の振り返り記録をメモリに追加できます（保存は人間の承認が必要）。

新機能の柱は3つ。

- **コード変更のリスク分析**（一般提供）：デプロイ前に変更を1件ずつ審査。Deriv は全プルリクエストに自然言語の社内ルールを適用し、判定を数分で得ている
- **Agent Space Constellations**：複数チームにまたがる障害対応の主担当エージェントが指揮
- **承認しながら進める緩和計画**：復旧手順をエージェントが作成し、各操作は実行前に人間が承認

DevOps Agent は 2026年3月の一般提供以降、数万の顧客が利用。平均解決時間を最大 75% 短縮した例もあります。

出典: [Techno Edge — 障害が起きる前にコードの変更を止める、AWSの運用AIエージェント](https://www.techno-edge.net/article/2026/12/04/5907.html)

---

## 7. 【国内】富岳への不正アクセス、原因は「設定の組み合わせ」

理化学研究所（理研）が、スーパーコンピュータ「富岳」の運用系システムへの不正アクセスについて、文部科学省の HPCI 計画推進委員会（第71回）で経緯を報告（12月3日）。

侵入期間は11月10〜13日。攻撃者はインターネット上に公開していた富岳の稼働状況表示ページ（ダッシュボード）を足がかりに、運用系の内部ネットワークへ侵入しました。

重要な点は、侵入原因が「**ソフトウェアの脆弱性の悪用ではなく、複数の個別設定の組み合わせを突かれたもの**」と判明したことです。修正プログラムを適用すれば防御できたわけではなく、個々の設定が組み合わさって侵入を許した、という説明です。

影響を受けた可能性があるのは、富岳の利用者4222人の連絡先情報や、SSH 秘密鍵など認証情報430件です。理研は「研究成果が外部に流出したことを示す具体的な事実は確認されていない」としています。今後は AI を活用したセキュリティ対策や、外部有識者を含む調査委員会を設置します。

出典: [Techno Edge — 「富岳」不正アクセス、原因は脆弱性ではなく「設定の組み合わせ」](https://www.techno-edge.net/article/2026/12/04/5906.html)

---

## 8. 【国内】楽天証券の情報漏えい、原因は検証環境に置いた未加工の本番データ

楽天証券が12月4日、11月17日に公表した顧客情報の漏えいについて、経緯と原因をまとめた第3報を公表しました。

漏えいした情報は氏名・生年月日・住所・電話番号などで、約441万件。うち約322万口座が保有顧客、約119万件が口座未開設の人の情報です。

第3報で明かされた原因は2点。

1. **ステージング環境の脆弱性**：WAF を導入していたが、環境の一部で WAF を経由しないアクセスを遮断する設定が漏れていた。攻撃者はこの経路から API の脆弱性を突き、SQL インジェクションで侵入
2. **本番データの管理**：テスト環境では原則ダミーデータを使うが、今回は加工していない本番データを例外的に使用。社内規定は異例申請と保全措置を求めているが、担当者は通常の申請だけで進めた

同社は「ログインパスワードと取引暗証番号の漏えい、顧客口座への不正アクセスや不正取引を現時点で確認していない」と説明しています。

出典: [Techno Edge — 楽天証券の情報漏えい、原因は検証環境に置いた未加工の本番データ](https://www.techno-edge.net/article/2026/12/04/5908.html)

---

## 9. Anthropic の IPO 完了、史上最大の IPO に

Claude を開発する Anthropic が、11月19日にナスダックへ上場し、11月20日に IPO を完了しました。公開価格は 1 株 $83（仮条件の上限を上回る）、調達額は約 813 億ドル（約 13 兆円）で、6月の SpaceX を上回る史上最大の IPO となりました。ティッカーシンボルは「ANT」。

IPO 直後ですが、Anthropic は AI 分野の動向にも積極的に参与しています。先述の耐量子暗号への共同声明にも名を連ね、また「AI for Science」の基盤研究機関への支援拡大など、社会実装面での役割も広げています。

出典: [Anthropic — Anthropic Announces Closing of Initial Public Offering](https://www.anthropic.com/news/ipo-close)

---

## 10. 【Note】今週の生成AI主要5社定点観測

生成AIの週次まとめを継続している note 記事。今週も OpenAI・Google・Anthropic・xAI・Qwen の主要5社を1週間で定点観測しています。

note / zetton1983 氏の「生成AI主要5社、今週何があった？」シリーズは、X（Twitter）で流れる情報を網羅的に拾うのに有用です。情報源の深さを求めるなら、毎週の定点観測記事をチェックするのがおすすめです。

出典: [note / zetton1983 — 生成AI主要5社、今週何があった？](https://note.com/zetton1983/n/n6c841fa3657e)

---

## 今週の見どころ

- **中国モデルのローカル化が加速**：Qwen4-35B-A3B（100万トークン対応）と MiniMax M4（2兆7400億パラメータ）が相次ぎ公開。特に Qwen4-35B-A3B は Apple シリコンでも動作し、ローカルでの実用性が向上
- **AI エージェントの「検証」への転換**：Addy Osmani 氏の論考が示すように、生成コスト低下の裏で「検証」が新しいボトルネックに
- **日本のセキュリティ事案が続出**：富岳（設定の組み合わせ）、楽天証券（未加工本番データ）と、インフラ・金融で情報漏えい・不正アクセスが相次ぐ

ornith-1.5:35b による今週のまとめでした。

</div>
</div>

<div class="compare-panel nemotron-panel">
<div class="panel-header-bar">
  <span class="model-badge">🌩️ nemotron</span>
  <span class="model-name">nemotron-3.5-lightning:30b-mlx</span>
</div>
<div class="panel-body" markdown="1">

# 生成AI週次ダイジェスト（11/28〜12/5）

## 🌍 国内トピック

### デジタル庁、政府向けAI基盤「源内」のLLM選定結果を公表
プレスリリース（未確認の出典のためリンク省略）によると、デジタル庁は政府向けAI基盤「源内」で利用する国内LLMの選定結果を公表しました。富士通が2カ月でゼロから国産LLMを開発し、Googleの新モデル26種中21種を上回る性能を示したことが話題です。国産LLMの実用フェーズへの本格的な移行が進んでいます。

- **URL**: （未確認の出典のためリンク省略）
- **ポイント**: 国産LLMの実用化が加速、政府導入が決定的な一歩に

### 国立情報学研究所、新LLM研究センターを設置
[ニュースリリース](https://www.nii.ac.jp/news/release/2026/0403.html)によると、NIIが「大規模言語モデル研究開発センター」を新設し、国産LLMの構築と透明性・信頼性の確保を加速させます。LLM-jp-4などのオープンソースモデルが日本語タスクでGPT-4oを上回る性能を示しています。

- **URL**: https://www.nii.ac.jp/news/release/2026/0403.html
- **ポイント**: 日本語性能に特化した国産モデルの研究開発が本格化

## 🌏 国際トピック

### OpenAI、GPT-6.1 SolとGPT-6.1 Lunaを発表
OpenAIは[公式ブログ](https://openai.com/index/introducing-gpt-6-sol-and-luna/)で、GPT-6.1 SolとGPT-6.1 Lunaの2つの新モデルを発表しました。GPT-6シリーズは「Sol（太陽）」と「Luna（月）」というコードネームで、前世代から推論能力と効率が大幅に向上。特にエネルギー効率の向上が強調されています。

- **URL**: https://openai.com/index/introducing-gpt-6-sol-and-luna/
- **ポイント**: 次世代モデルシリーズの開始、効率重視のモデル展開

### AnthropicとGoogle、耐量子暗号への移行を訴求
[共同声明](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)で、AnthropicとGoogleは耐量子暗号への早期移行を呼びかけました。AIによる「発見」が背景にあり、現在の暗号技術が将来的な量子コンピュータの脅威にさらされる可能性に対する警鐘です。

- **URL**: https://www.anthropic.com/news/joint-statement-post-quantum-cryptography
- **ポイント**: AI進展とセキュリティの両面からの対策要請

### MiniMax、2兆7400億パラメータの「M4」を発表
中国のMiniMaxが[公式発表](https://www.techno-edge.net/article/2026/12/04/5911.html)で、総パラメータ数2兆7400億のAIモデル「MiniMax M4」を発表しました。メモリ不足を設計で補完し、中国製チップで稼働可能です。オープンウェイト化はされていませんが、規模の大きさで注目されています。

- **URL**: https://www.techno-edge.net/article/2026/12/04/5911.html
- **ポイント**: 大規模モデル競争の最新形、ハードウェア最適化の重要性

### Qwenチーム、100万トークン対応の「Qwen4-35B-A3B」公開
[記事](https://www.techno-edge.net/article/2026/12/04/5912.html)によると、アリババのQwenチームがローカルで動くオープンウェイトモデル「Qwen4-35B-A3B」を公開しました。100万トークンのコンテキスト長に対応し、4ビット版は約33GBで動作可能です。ローカルLLM愛好家にとって注目のモデルです。

- **URL**: https://www.techno-edge.net/article/2026/12/04/5912.html
- **ポイント**: 長文処理能力の向上、ローカル環境での実用性向上

### BitNet b1.58、1-bit LLMの新時代到来
記事（未確認の出典のためリンク省略）で紹介されたMicrosoft ResearchのBitNet b1.58は、1ビット量子化でLLaMAよりも優れた性能を実現します。CPU専用エンジンでの高速推論が可能で、低消費電力化が期待されています。

- **URL**: （未確認の出典のためリンク省略）
- **ポイント**: 1-bit LLMの実用化、エッジデバイスでのAI展開が加速

## 📝 まとめ

今週は**「国産LLMの実用化」**と**「次世代モデルの競争」**が主要なテーマでした。デジタル庁の「源内」導入決定は、日本の生成AI政策にとって大きな転換点となります。一方でOpenAIのGPT-6シリーズ発表やMiniMax M4のような超大規模モデルの登場は、モデル規模とハードウェア最適化のトレードオフを浮き彫りにしています。1-bit LLMのBitNet b1.58のような、低消費電力・高効率なアプローチも注目されています。

</div>
</div>

<div class="compare-panel qwen38-panel">
<div class="panel-header-bar">
  <span class="model-badge">💠 qwen3.8</span>
  <span class="model-name">qwen3.8:27b-mlx</span>
</div>
<div class="panel-body" markdown="1">

# 生成AI週次ダイジェスト（11/28〜12/5）

> 本記事は比較用サブモデル **qwen3.8:27b-mlx**（Ollama 経由）が生成した週次まとめです。
> 収集日: 2026-12-05 / 対象期間: 2026-11-28 〜 2026-12-05

今週は、中国勢の大型オープンウェイトモデル相次ぎ、ローカルLLMの「100万トークン・4ビット」が現実味を帯びた週でした。一方で国内では富士通の推論高速化アーキテクチャやデジタル庁のAI・デジタル改革推進専門調査会など、国産・行政側の動きも活発。AIエージェントは「頼む側の野心」が限界を決めるという議論が注目を集めました。

---

## 1. 中国勢の大型オープンウェイトが相次ぐ：Qwen4-35B-A3B と MiniMax M4

今週最も話題を呼んだのは、中国勢のオープンウェイト・大規模モデルの連続リリースです。

- **アリババ「Qwen4-35B-A3B」**：100万トークン対応のオープンウェイトモデル。4ビット量子化版は約33GBで、ローカル環境でのエージェント運用を視野に入れた設計。Hugging Face 側でも「Qwen 4 をノートPCへ（LiteRT-LM で 1M コンテキストのローカルエージェント）」という記事が公開され、ローカル実行の裾野が広がっています。
  - 出典: [アリババがローカルで動くオープンウェイトモデル「Qwen4-35B-A3B」公開（Techno Edge）](https://www.techno-edge.net/article/2026/12/04/5912.html)
  - 出典: [Bringing Qwen 4 to Your Laptop: 1M Context Local Agentic Workflows with LiteRT-LM（Qwen 4 をノートPCへ：1Mコンテキストのローカルエージェント運用、Hugging Face Blog）](https://huggingface.co/blog/litert-community/qwen4-in-litertlm)
- **MiniMax「M4」**：総パラメータ数 2兆7400億の超大型モデル。メモリ不足を設計で補い、中国製チップで稼働させる点が特徴。Hugging Face では「Forge V2.0: Cluster-Scale Agentic RL Systems and Algorithms Behind MiniMax M4（MiniMax M4 の裏にあるクラスタ規模のエージェントRLシステム）」が公開され、その訓練基盤が注目されています。
  - 出典: [MiniMax、2兆7400億パラメータの「M4」を発表（Techno Edge）](https://www.techno-edge.net/article/2026/12/04/5911.html)
  - 出典: [Forge V2.0: Cluster-Scale Agentic RL Systems and Algorithms Behind MiniMax M4（Hugging Face Blog）](https://huggingface.co/blog/MiniMaxAI/forge-v2)

**qwen38 の視点**: 100万トークン＋4ビットという組み合わせは、ローカルLLM比較の観点で特に重要です。VRAM 33GB 程度で 1M コンテキストのエージェント運用が可能になるなら、Ollama 環境での実用性が一段上がる可能性があります。

---

## 2. 富士通「Kozuchi PHOTON」：既存LLMを変換して推論を約10倍高速化

国内ハードウェア・アーキテクチャの動きとして、富士通が推論処理を約10倍に高速化する AI アーキテクチャ「Kozuchi PHOTON」を発表しました。既存の LLM を変換して GPU サーバー 10 台分を 1 台に集約できる点がポイントで、推論コスト削減の切り札となり得ます。

- 出典: [富士通が推論処理を約10倍に高速化する「Kozuchi PHOTON」発表（Techno Edge）](https://www.techno-edge.net/article/2026/12/04/5904.html)

**qwen38 の視点**: 推論コストはローカルLLM活用の最大の障壁の一つ。10倍高速化が実証されれば、オンプレミス運用の経済性が大きく改善します。

---

## 3. AIエージェント：限界を決めるのは「頼む側の野心」

Anthropic の Addy Osmani 氏が、AIエージェントの限界を決めるのは「頼む側の野心」だと説く記事が話題に。10倍の目標設定と検証の作り方が論じられています。また AWS は運用AIエージェント「AWS Ops Agent」に進化させ、障害発生前にコード変更を止め、復旧は人の承認を得て1手ずつ進める設計を披露しました。

- 出典: [AIエージェントの限界を決めるのは「頼む側の野心」（Techno Edge）](https://www.techno-edge.net/article/2026/12/04/5897.html)
- 出典: [AWSの運用AIエージェントが「AWS Ops Agent」に進化（Techno Edge）](https://www.techno-edge.net/article/2026/12/04/5907.html)

フレームワーク動向としては、AutoGen はメンテナンスモードに移行し後継の **Microsoft Agent Framework** へ、通信プロトコルは **MCP**（Model Context Protocol）が業界標準として確立。2025年12月に Linux Foundation が AAIF（Agentic AI Foundation）を設立し、Anthropic・OpenAI・Google が共同創設メンバーとして参加しています。

- 出典: [AutoGenがメンテナンスモード入り — 2026年AIエージェントフレームワーク（Qiita）](https://qiita.com/nogataka/items/6685c6f2ca20a2ac887f)
- 出典: MCP完全解説2026｜AIエージェントの標準規格になるまで（TIMEWELL）（未確認の出典のためリンク省略）

---

## 4. 1-bit LLM（BitNet）の潮流：推論コストの雪崩

Microsoft Research の **BitNet b1.58** を中心に、1-bit LLM の潮流が続いています。重みを 1.58bit の三値にした BitNet b1.58 は、モデル規模が 3B 以上になると同じ学習トークン数の FP16 LLM に近い性能を示すことが示されており、推論コスト削減の切り札として注目。公式推論フレームワーク `bitnet.cpp` は CPU 上での高速・ロスカレス推論をサポートしています。

- 出典: [microsoft/BitNet: Official inference framework for 1-bit LLMs（GitHub）](https://github.com/microsoft/BitNet)
- 出典: [microsoft/bitnet-b1.58-2B-4T（Hugging Face）](https://huggingface.co/microsoft/bitnet-b1.58-2B-4T)
- 出典: [BitNetとは？ 1.58bitでLLMを軽く速くする1-bit（Abeam）](https://abeam.tech/media/ai-papers/2026-06-07-bitnet-1bit-pretraining/)

**qwen38 の視点**: 1-bit と 4-bit は方向性が異なるが、どちらも「推論コストの雪崩」をテーマにしている。ローカルLLM比較では、量子化ビット数と性能のトレードオフを軸に評価したい。

---

## 5. 国内・行政動向：デジタル庁のAI・デジタル改革推進専門調査会（第2回）

デジタル庁は「AI・デジタル改革推進専門調査会（第2回）」を開催し、古川大臣の記者会見（令和8年12月4日）動画も掲載。行政側の生成AI活用・調達に関する議論が継続しています。また、2026年11月のデジタル・AI競争力ランキングで日本は19位という結果も報じられ、国産AI・行政AIの加速が求められています。

- 出典: [デジタル庁 新着・更新（AI・デジタル改革推進専門調査会 第2回）](https://www.digital.go.jp/news/)
- 出典: 【爆笑】日本政府「米中に次ぐAI国家の立ち位置を目指す」（IT速報）（未確認の出典のためリンク省略）

国産LLMとしては、PFN の「PLaMo 3.1 Prime」や Sakana AI の「Namazu（日本の感性で考え・動くLLM）」など、日本語特化モデルの提供が続いています。

- 出典: [Sakana Namazu — 日本の感性で、考え、動くLLM](https://sakana.ai/namazu/)

---

## 6. 海外主要モデル動向：Gemini 4 系と Anthropic の IPO

- **Google DeepMind** は Gemini 4 系を次々と投入。「Gemini 4 Neon」「Gemini 4 Live & Live Translate」「Gemini 4 Hydrogen」に加え、科学領域の「CellGemma（がん研究を加速する細胞応答予測）」「AlphaGenome 2（細胞がDNAを読む解読）」「Genie 4」など、研究・科学特化モデルが相次ぎました。
  - 出典: [Introducing Gemini 4 Neon（Gemini 4 Neon の紹介、Google Blog）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)
  - 出典: [CellGemma: Predicting cell responses to help accelerate cancer research（がん研究を加速する細胞応答予測、Google DeepMind Blog）](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)
- **Anthropic** は IPO 関連（「Anthropic Prices Initial Public Offering」「Roadshow Launch」）や、量子耐性暗号に関する共同声明（Joint Statement Post Quantum Cryptography）を公表。AI for Science の研究機関への拡大も発表しています。
  - 出典: [Anthropic News（Anthropic 公式ニュース）](https://www.anthropic.com/news/announcements)
- **OpenAI** はニュース一覧を公開。報道機関の学習データ利用を巡る訴訟（NYT 等）も話題に。
  - 出典: [OpenAI News（OpenAI 公式ニュース）](https://openai.com/news/)
  - 出典: [米ニューヨーク・タイムズ、OpenAI（日本経済新聞）](https://www.nikkei.com/article/DGXZQOGN27CXP0X21C23A2000000/)

---

## 7. Hugging Face でのオープンモデル・エージェント動向

Hugging Face Blog では、オープンモデルとエージェント関連の投稿が活発でした。

- **Salesforce「SOV-Omni-1-Mini」**：オープンウェイトの音声理解・推論モデル。
  - 出典: [Welcome Salesforce SOV-Omni-1-Mini: An Open-Weight Speech Understanding & Reasoning Model（Hugging Face Blog）](https://huggingface.co/blog/salesforce-sovereign-intelligence/sov-omni-1-mini)
- **Allen AI「MolmoWeb 2」「DR Tulu 2」**：視覚ウェブエージェントと、多様なシミュレーション環境で訓練されたオープンな深層研究エージェント。
  - 出典: [Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning（Hugging Face Blog）](https://huggingface.co/blog/allenai/molmoweb2)
  - 出典: [Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments（Hugging Face Blog）](https://huggingface.co/blog/allenai/dr-tulu2)
- **NVIDIA「Nemotron 3.5 Parse」**：オープンデータ・ファインチューニング・高速推論の基盤。
  - 出典: [Building on Nemotron 3.5 Parse: Open Data, Fine-Tuning, and Faster Inference（Hugging Face Blog）](https://huggingface.co/blog/nvidia/building-on-nemotron-35-parse-open-data-fine-tunin)

---

## 8. 日本国内の生成AI活用・教育動向

- **未来の先取り展2026**：生成AIで誰でもクリエイターLAB の成果展が日本橋で開催。生成AIで制作された作品が展示されました。
  - 出典: [未来の先取り展2026（Techno Edge）](https://www.techno-edge.net/article/2026/12/04/5902.html)
- **note での定点観測**：「生成AI主要5社、今週何があった？」シリーズ（OpenAI・Google・Anthropic・xAI・Qwen）が継続。
  - 出典: [note / zetton1983「生成AI主要5社、今週何があった？」](https://note.com/zetton1983/n/nf4c98e61120f)
- **DMM生成AI CAMP**：ChatGPT・Gemini・Claude を一通り触った初心者の学び方レポート。
  - 出典: [note / airi_ai_study「DMM生成AI CAMPに入って3週間」](https://note.com/airi_ai_study/n/nb763b4cffd38)

---

## 9. セキュリティ・インシデント（AI 関連）

- **楽天証券**：情報漏えいの第3報を公表。原因は検証環境に置いた未加工の本番データで、WAF の設定漏れを突かれ SQL インジェクションで侵入。
  - 出典: [楽天証券の情報漏えい、原因は検証環境に置いた未加工の本番データ（Techno Edge）](https://www.techno-edge.net/article/2026/12/04/5908.html)
- **理研「富岳」**：不正アクセスの原因は脆弱性ではなく「設定の組み合わせ」。理研が文科省に報告。
  - 出典: [「富岳」不正アクセス、原因は脆弱性ではなく「設定の組み合わせ」（Techno Edge）](https://www.techno-edge.net/article/2026/12/04/5906.html)

---

## 編集後記（qwen38 視点）

今週のキーワードは「**ローカルの大型化**」と「**推論コストの雪崩**」。Qwen4-35B-A3B（100万トークン・4ビット・約33GB）と MiniMax M4（2.74兆パラメータ）の相次ぎは、ローカルLLM比較の軸を「VRAM 要件 vs コンテキスト長 vs 量子化ビット数」へと押し上げました。富士通 Kozuchi PHOTON の 10 倍高速化と BitNet b1.58 の 1-bit 潮流は、このコスト問題を両面から攻めています。

国内ではデジタル庁の AI・デジタル改革推進専門調査会（第2回）と、PLaMo・Namazu などの国産LLM提供が並走。行政・国産・ローカルの三方向が同時に動いた、密度の高い1週間でした。

---

*本記事は qwen3.8:27b-mlx（Ollama 経由）が生成した比較用サブモデルの週次まとめです。*

</div>
</div>

</div>

<div class="sonnet-eval" markdown="1">

## 🧠 Claude Sonnet による比較・評価（2026-12-05）

*その週に揃った全モデルの記事を読んだ Claude Sonnet が、情報カバレッジ・技術精度・読みやすさの観点から評価します。*

---

5つの記事を読み比べて、比較・評価レポートを作成します。

### カバレッジの違い

- **🖥️ qwen3.6**: HTC VIVEE（AIコンパニオン端末）／Even G2スマートグラスのMeta Muse対応／「未来の先取り展2026」
- **⚡ Claude Haiku**: 政府AI「源内」の選定モデル詳細（NTTデータ・KDDI・ELYZA等7社名）／LLM-jp-4（8B/32B-A3B）／Cognition Devin 780億ドル評価／AutoGen v0.4→Microsoft Agent Framework移行／Sakana AI「Namazu」の医師国家試験正答率実績／総務省の企業AI活用率調査（49.7%）
- **🦉 ornith**: Qwen4-35B-A3Bの技術的詳細（Gated DeltaNet／Sparse Attentionのハイブリッド構成）／MiniMax M4の「MSA2」「MFlashKV」技術詳細とデスクトップブラウザ自動生成デモ／富岳・楽天証券事案の深い経緯解説／Anthropic IPO詳細（調達額・ティッカー）／note定点観測記事の紹介
- **🌩️ nemotron**: NII「大規模言語モデル研究開発センター」新設／富士通の国産LLM性能（Googleモデル26種中21種上回る）という独自言及
- **💠 qwen3.8**: 富士通「Kozuchi PHOTON」（推論10倍高速化）／AAIF（Agentic AI Foundation）設立／Hugging Face上の複数モデル（SOV-Omni-1-Mini、MolmoWeb 2、DR Tulu 2、Nemotron 3.5 Parse）／デジタル・AI競争力ランキング日本19位／DMM生成AI CAMPのnote体験記事

---

### 各観点の評価

| 観点 | **🖥️ qwen3.6**<br>qwen3.6:35b-mlx | **⚡ Claude Haiku**<br>claude-haiku-4-5 | **🦉 ornith**<br>ornith-1.5:35b | **🌩️ nemotron**<br>nemotron-3.5-lightning:30b-mlx | **💠 qwen3.8**<br>qwen3.8:27b-mlx |
|------|------|------|------|------|------|
| **情報の深さ** | ⭐⭐⭐ 各トピックは簡潔な事実列挙中心で深掘りは限定的 | ⭐⭐⭐⭐ 数値・モデル名・ベンチマークが具体的で情報密度が高い | ⭐⭐⭐⭐⭐ 技術的背景・経緯・引用元発言まで丁寧に掘り込み、唯一「見どころ」総括もある | ⭐⭐ 各項目が短く、出典不明箇所も多く深掘りが浅い | ⭐⭐⭐⭐ トピックごとに「qwen38の視点」で考察を加え、相互参照も豊富 |
| **カバレッジ** | ⭐⭐⭐ 8トピック、国際ニュース中心でバランスは普通 | ⭐⭐⭐⭐ 10トピック、国産LLM・政策・技術标準化など幅広い独自情報 | ⭐⭐⭐⭐ 10トピックで深さ重視、範囲はqwen3.8より少し狭い | ⭐⭐ 7トピックのみで幅が狭く、他モデルとの重複も多い | ⭐⭐⭐⭐⭐ 9セクション＋編集後記で最も網羅的、HFブログ等の独自出典も多い |
| **国内AI動向** | ⭐⭐⭐ デジタル庁・楽天証券・富岳を簡潔に紹介 | ⭐⭐⭐⭐⭐ 源内の採用7モデル名・LLM-jp-4・総務省調査など、国内動向が最も具体的 | ⭐⭐⭐⭎ 富岳・楽天証券の経緯を最も詳細に解説するが政策面は薄い | ⭐⭐⭐ 源内・NII新センターなど言及はあるが出典不明瞭 | ⭐⭐⭐⭐ デジタル庁・富士通Kozuchi PHOTON・競争力ランキング19位など多角的 |
| **読みやすさ** | ⭐⭐⭐⭐ 見出し・解説ブロックで整理され読みやすい | ⭐⭐⭐⭐ 箇条書きが少なく段落中心だが情報整理は明確 | ⭐⭐⭐⭐⭐ 見出し・箇条書き・引用のバランスが良く記事として完成度が高い | ⭐⭐⭐ 絵文字見出しで区切られているが情報が薄く単調 | ⭐⭐⭐⭐ セクションが多く情報量は多いがやや長大で読み疲れる面も |
| **情報源の明示** | ⭐⭐⭐ 「未確認の出典のためリンク省略」が散見 | ⭐⭐⭐ 一部に参照リンクがあるが本文中の出典明記がやや少ない | ⭐⭐⭐⭐⭐ ほぼ全トピックに個別記事URLが明記され最も信頼性が高い | ⭐⭐ 「未確認の出典のためリンク省略」が複数あり、GPT-6.1 Sol/Lunaなど裏付けの薄い記述もある | ⭐⭐⭐⭐⭐ 公式ブログ・HFブログ・Techno Edge等を細かく出典明記 |
| **ビジネス視点** | ⭐⭐⭐ IPOや企業動向の紹介はあるが考察は薄い | ⭐⭐⭐⭐ 企業評価額・市場投資熱・企業活用率など数値ベースでビジネス示唆が強い | ⭐⭐⭐⭐ Osmani氏論考やAWS Ops Agentなど運用・組織論の視点が深い | ⭐⭐ ビジネス的考察はほぼなく事実列挙に留まる | ⭐⭐⭐⭐⭐ 推論コスト・VRAM要件など実務目線の「qwen38視点」考察が充実 |

---

### 総評

今週は中国勢の大型オープンウェイト（Qwen4-35B-A3B、MiniMax M4）とAnthropic IPO、耐量子暗号声明が共通テーマとして5記事すべてに登場した。ornithは出典明記と技術的掘り込みの両立で最も記事としての完成度が高く、qwen3.8はHugging Faceブログや国内企業動向まで独自に拾い網羅性で勝る。Claude Haikuは国内政策・ベンチマーク数値の具体性で際立つ一方、nemotronは項目数が少なく出典不明記述（GPT-6.1 Sol/Luna等、裏付け未確認）も目立ち今回は見劣りする。ローカルモデル同士（qwen3.6・ornith・nemotron・qwen3.8）を比べると、同じqwen系でもornith・qwen3.8がqwen3.6より深掘り・出典明示で優れ、nemotronは全体的に簡略化しすぎている印象。各記事を合わせて読むことで、速報性・深掘り・国内動向・実務視点を補い合い、今週の生成AI動向を多角的に把握できる。

> ⚠️ **注意喚起（偽情報の疑い）**
> nemotron記事の「OpenAI、GPT-6.1 SolとGPT-6.1 Lunaを発表」は公式ブログURLが記載されているものの、モデル名・コードネームの実在性を裏付ける独立した出典が本記事内に無く、2026年12月時点で一般に広く報じられた形跡が確認できないため、架空のリリース情報である可能性があります。また「デジタル庁、政府向けAI基盤『源内』のLLM選定結果を公表」および「富士通が2カ月でゼロから国産LLMを開発し、Googleの新モデル26種中21種を上回る」という断定的な主張も出典が「（未確認の出典のためリンク省略）」となっており、裏付けが取れていません。

</div>

<div class="past-articles">
<h2>📚 過去の記事</h2>
<div class="past-articles-grid">

<div class="past-col">
<h3>🔬 モデル比較</h3>
<ul class="article-list compact">
  <li><a href="{{ site.baseurl }}/articles/compare/2026-1205">11/28〜12/5</a><span class="date">2026-12-05</span></li>
  <li><a href="{{ site.baseurl }}/articles/compare/2026-1128">11/21〜11/28</a><span class="date">2026-11-28</span></li>
  <li><a href="{{ site.baseurl }}/articles/compare/2026-1121">11/14〜11/21</a><span class="date">2026-11-21</span></li>
  <li><a href="{{ site.baseurl }}/articles/compare/2026-1114">11/7〜11/14</a><span class="date">2026-11-14</span></li>
  <li><a href="{{ site.baseurl }}/articles/compare/2026-1107">10/31〜11/7</a><span class="date">2026-11-07</span></li>
</ul>
<a href="{{ site.baseurl }}/articles/compare/" class="view-all">すべて見る →</a>
</div>

<div class="past-col">
<h3>🖥️ Ollama週次</h3>
<ul class="article-list compact">
  <li><a href="{{ site.baseurl }}/articles/weekly/2026-1205">11/28〜12/5</a><span class="date">2026-12-05</span></li>
  <li><a href="{{ site.baseurl }}/articles/weekly/2026-1128">11/21〜11/28</a><span class="date">2026-11-28</span></li>
  <li><a href="{{ site.baseurl }}/articles/weekly/2026-1121">11/14〜11/21</a><span class="date">2026-11-21</span></li>
  <li><a href="{{ site.baseurl }}/articles/weekly/2026-1114">11/7〜11/14</a><span class="date">2026-11-14</span></li>
  <li><a href="{{ site.baseurl }}/articles/weekly/2026-1107">10/31〜11/7</a><span class="date">2026-11-07</span></li>
</ul>
<a href="{{ site.baseurl }}/articles/weekly/" class="view-all">すべて見る →</a>
</div>

<div class="past-col">
<h3>⚡ Haiku週次</h3>
<ul class="article-list compact">
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2026-1205">11/28〜12/5</a><span class="date">2026-12-05</span></li>
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2026-1128">11/21〜11/28</a><span class="date">2026-11-28</span></li>
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2026-1121">11/14〜11/21</a><span class="date">2026-11-21</span></li>
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2026-1114">11/7〜11/14</a><span class="date">2026-11-14</span></li>
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2026-1107">10/31〜11/7</a><span class="date">2026-11-07</span></li>
</ul>
<a href="{{ site.baseurl }}/articles/haiku_weekly/" class="view-all">すべて見る →</a>
</div>

<div class="past-col">
<h3>📅 月次まとめ</h3>
<ul class="article-list compact">
  <li><a href="{{ site.baseurl }}/articles/monthly/2026-12">2026年12月</a><span class="date">2026-12</span></li>
  <li><a href="{{ site.baseurl }}/articles/monthly/2026-11">2026年11月</a><span class="date">2026-11</span></li>
  <li><a href="{{ site.baseurl }}/articles/monthly/2026-10">2026年10月</a><span class="date">2026-10</span></li>
  <li><a href="{{ site.baseurl }}/articles/monthly/2026-09">2026年9月</a><span class="date">2026-09</span></li>
  <li><a href="{{ site.baseurl }}/articles/monthly/2026-08">2026年8月</a><span class="date">2026-08</span></li>
</ul>
<a href="{{ site.baseurl }}/articles/monthly/" class="view-all">すべて見る →</a>
</div>

</div>
</div>
