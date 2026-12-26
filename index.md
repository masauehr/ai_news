---
layout: compare
title: 生成AI週次ダイジェスト
---

<div class="compare-header">
  <h1>🔬 モデル比較（12/19〜12/26）</h1>
  <div class="compare-meta">
    <span class="badge ollama">🖥️ qwen3.6</span> <span style="font-family:monospace;font-size:0.82rem;color:#666">qwen3.6:35b-mlx（土曜 09:00 生成）</span>
    <span class="badge haiku">⚡ Claude Haiku</span> <span style="font-family:monospace;font-size:0.82rem;color:#666">claude-haiku-5-5（土曜 13:00 生成）</span>
    <span class="badge ornith">🦉 ornith</span> <span style="font-family:monospace;font-size:0.82rem;color:#666">ornith-1.5:35b（土曜 10:00 生成）</span>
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

# 生成AI週次ダイジェスト（12/19〜12/26）

今週も生成AI界隈は非常に活発でした。Google DeepMindからはGemini Helium、Titanium、Decision 2、Lyria 4など多岐にわたる新モデルが相次ぎ発表され、AnthropicもClaude Opus 5.6/Sonnet 5.6をリリースしています。日本国内では、デジタル庁「源内」のエージェント利用が対話型チャットを上回り、コロプラのAIエージェント基盤事例、メルカリのTPU移行事例などが注目されました。

---

## 1. Google DeepMind: Gemini Helium — 高速・低コストな「実務特化」モデル

Google DeepMindは12月23日（一部情報では24日付）、Geminiシリーズの新モデル**Gemini Helium**を発表しました（[Google Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)）。

Heliumは「高頻度なワークロード」「並列サブエージェント」「複雑な日常タスク」に最適化されたモデルで、デフォルトの思考設定でもGemini Hydrogenと同等以上の知能スコアを達成しつつ、出力トークンを40%以上削減します。内部のライブコーディングテストではコストを20〜30%低減し、xhigh思考レベルではコーディングターンを2倍高速に完了させます。

主な特徴:
- **マルチステップ業務ワークフロー**でクラストップ（Zapier AutomationBench v1.5で52.0%）
- **Code Arena: WebDev**でHydrogenより56ポイント上昇（1,755）、トップ10最速モデルに
- **SWE-sweep**でもHydrogenを上回るスコア（9.1% vs 5.3%、並列サブエージェント使用時18.9%）
- **Artificial Analysis Intelligence Index v5.1**で55点（Hydrogenは50点）

価格は1M入力トークン$1.50、1M出力トークン$7.50、コンテキスト窓は1Mトークン。Gemini API、Google AI Studio、Google Antigravity、Gemini for Business、Geminiアプリ、AI Modeで利用可能です。

また、サイバーセキュリティ特化版**Gemini Helium for Cyber**もFairwind Programの承認済みアカウント向けに提供開始されています。

## 2. Google DeepMind: Gemini Titanium — 最先端サイバー防御モデル

Googleは**Gemini Titanium**を発表し、AI支援サイバー攻撃が増加する中、最先端のサイバー防御能力を提供するとしました（[Google Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)）。

TitaniumはChromeのセキュリティチームによるCodeMender（自動脆弱性発見・パッチ適用エージェント）でテストされ、競合モデルの5倍多い検証済み脆弱性を発見し、140件の未知の脆弱性も特定しました。パッチ品質も97%以上で他モデルを上回りました。

WizのRed Agent（AIペネトレーションテスター）では、内部プロキシの許可リストバイパスを通じた認証なしクラウドアクセスを15分で達成（従来370時間以上のエージェント時間でゼロだった）。Mandiant Consultingでは、37脆弱性を持つテストネットワークで全権限昇格パスを2時間以内に達成しました。

また、Fairwind Programの新tier**Fairwind Beacon**が導入され、重要インフラ防御や専門的なセキュリティテスト向けにより厳格な審査とガードレールを提供します。

## 3. Google DeepMind: Gemini Decision 2 — 決定特化モデルの登場

Googleは**Gemini Decision 2**を発表しました（[Google Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)）。これはテキスト生成ではなく、入力（テキスト、画像、音声、動画、PDF）と固定質問に対して、各選択肢の確率スコアを1ステップで返す「決定モデル」です。

Artificial Analysis Decision Indexで79点（トップタイ）、APIレイテンシは120-170ms。前月のGemini Decisions API以来、300億件以上の決定がAPIを通じて行われています。

ユースケース:
- **YouTubeレコメンド**: 動画の品質信号を大規模に評価
- **Google Shopping**: 信頼性・価格競争力を基準に最適なオファーを選択
- **コンプライアンスチェック**: 256Kトークンの長文書に対して並列のポリシーチェックを実行
- **音声通話評価**: 録音から品質チェック、コンプライアンスフラグ、ルーティングを1ステップで

価格は1M入力トークン$0.10、出力トークン無料。Gemini Decisions API、Google AI Studio、Gemini for Businessで利用可能です。

## 4. Google DeepMind: Lyria 4 — 音楽生成を「共創作」へ進化

Google DeepMindは音楽生成モデル**Lyria 4**を発表しました（[Google Blog](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)）。

Lyria 4は「スタジオの共同作業者」として設計され、曲を生成する前に構造計画を立て、ユーザーの録音データを活用し、特定のセクションや楽器だけを変更しながら他の部分は維持する編集機能を提供します。

主な機能:
- **Song Plan**: 生成前にBPM、楽器編成、歌詞、セクション構成（イントロ、ビルドアップ、ビース、サビ、ブリッジ、アウトロ）をタイムスタンプ付きでマッピング
- **Audio References**: ドラムパターン、ギターリフ、ボーカルテイクなどの単一ステムをアップロードし、それを基に新しい楽器やボーカルを追加
- **Section/Stem Editing**: 特定のセクションの歌詞書き換えや楽器の置き換えが可能。プロンプト制御によるstem編集でボーカルを維持したままバックアレンジを変更
- **Genre Swap**: アコースティックバラードからクラブミックスへなど、ジャンル全体を切り替え
- **Lyric Translation**: 英語、スペイン語、フランス語、イタリア語、ポルトガル語、日本語などで歌詞を翻訳し、ボーカルタイムバー・メロディ・リズムを保持

48kHzオーディオで最大5分間のトラック生成に対応。Google Flow Music、Gemini API、Google AI Studio、Geminiアプリ（AI Ultraサブスクライバー向け）、YouTube Dream Trackで利用可能です。

## 5. Google DeepMind: Gemini Live 1 / Duplex 1 — リアルタイム音声・ビデオ対話の最前線

Googleは**Gemini Live 1**と**Gemini Live Duplex 1**を発表しました（[Google Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/)）。

**Gemini Live 1**は70+言語、2000+ボイスに対応する本番グレードのリアルタイムダイアログモデル。マルチリンガルのタスク完了能力と、思考しながら複数ステップのツール呼び出しを実行する能力を強化。

**Gemini Live Duplex 1**は初のフルデュプレックスモデルで、「見る・聴く・話す」を同時に実行。英語最適化（2000+ボイス対応）で、ユーザーが話している間も聞き続け、「mm-hmm」「right」などの短いリアクションを示し、自然なタイミングで割り込みます。

LiveAV-Benchという新しいベンチマークも公開され、リアルタイム音声・ビデオの両方を評価。Duplex 1はFull-Duplex-Bench v1.5で88.4%の平均点を記録しました。

## 6. Anthropic: Claude Opus 5.6 / Sonnet 5.6 — コーディング・分析・視覚作業の強化

Anthropicは12月21日、**Claude Opus 5.6**と**Claude Sonnet 5.6**を発表しました（[Anthropic News](https://www.anthropic.com/news/announcements)）。

Opus 5.6は複雑なコーディング、知識作業、インタラクティブアーティファクトに新たな深みをもたらし、Sonnet 5.6は日常レポート、レビュー、バグ修正により高品質な出力を提供します。価格は前世代と同様。2倍の利用率制限と無料リセットも提供されています。

また、Claude Conjecturesとして、Claudeを用いて公開科学データから注目すべきパターンを検索し、生物分野で数万件の候補発見をカタログ化。最も有望なアイデアに対して最大$1億のグラントを提供すると発表しました（12月17日）。

## 7. NVIDIA: Kumo-Labs TLP — テーブルデータをLLMの入力モダリティに

NVIDIAは**Kumo-Labs Tabular Language Prediction (TLP)**モデルをHugging Faceで公開しました（[Hugging Face Blog](https://huggingface.co/blog/nvidia/nvidia-kumo-labs-tabular-language-prediction-model)）。

これはテーブルデータをLLMの新しい入力モダリティとして扱うマルチモーダルLLM。Kumo Tabular（TFM: Table Foundation Model）エンコーダーとNemotron 3 Nano LLMを組み合わせたモデルで、テーブルを「テキスト化」せずに直接処理できます。

特徴:
- テーブルのラベル付き行とクエリ行をTFMが読み取り、プロジェクターがクエリの表現をLLMのトークン埋め込み空間にマッピング
- 71,000行のテーブルを262Kコンテキスト窓を超えて処理可能（テキスト化すると約21Mトークン必要）
- 合成データのみで事前トレーニング、OpenMDW-1.1ライセンスで商用利用可能

## 8. NVIDIA: Nemotron 3.5 Transcribe — プロンプト言語依存性の深刻さ

NVIDIAの指示従順音声モデル**Nemotron 3.5 Transcribe**に関する分析がBlueWillow Intelligenceによって公開されました（BlueWillow（未確認の出典のためリンク省略））。

英語のプロンプトでアラビア語のタスクを実行すると、深刻なスクリプト幻覚（script-hallucination）脆弱性が露呈。ネイティブアラビア語プロンプトを使用することでWER（単語誤り率）が11.28ポイント低下しました。これはLLMの言語依存性が音声認識でも重大な課題であることを示しています。

## 9. Google: AIエージェントのリアルタイムセキュリティ監視

Google DeepMindはAIエージェントのアクションに対するリアルタイムセキュリティ監視エージェントを発表しました（[Google Blog](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)）。

従来の静的ルールや単独のAIモニターでは対応できないオープンエンドなタスクに対し、ルールベースコードと選択的AI推論を組み合わせるハイブリッドアプローチを採用。エージェントが実際にアクションを実行する前に検査し、リスクを検出したら自動ブロック、高リスクアクションは承認待ちまたは停止します。

結果:
- 純粋なAIモニター比で攻撃を4分の1に低減
- Gray Swan AI評価で既存ガードレール単独より約3倍攻撃を低減
- 自動化レッドチーム攻撃に対して攻撃を半減
- リアルワークフローの99%近くが中断なしで通過

Google内部では数千万件の開発者アクションを保護しており、Google AntigravityのAutoモードやGeminiアプリのコード実行でもロールアウト開始済み。

## 10. デジタル庁「源内」: エージェントチャット実行回数が対話型チャットを初上回る

デジタル庁は12月25日、政府職員向け生成AI環境「ガバメントAI 源内」で、AIエージェント機能「エージェントチャット」の実行回数が通常の対話型チャットを初めて上回ったと発表しました（[TechnoEdge](https://www.techno-edge.net/article/2026/12/25/6169.html)）。

12月14日の週の平日1日あたりの実行回数は:
- エージェントチャット: 4万6720回
- 対話型チャット: 4万505回

エージェントチャットを利用した職員は8811人、対話型チャットは1万7519人。源内全体の月間利用回数は11月に124万123回（前月比52.2%増）に達しました。11月に利用した職員は3万5993人（約18万人の2割）。累計登録者は9万3207人（12月21日時点）。

今後は個人用Webアプリ開発環境「源内工房」と、スキルを政府横断で共有する「源内ライブラリ」も提供する計画です。

## 11. コロプラ: 全社AIエージェント基盤「William」— 乱立したエージェントを「つなぐ」窓口役

Google Cloudは12月25日、ゲーム会社コロプラの全社向けAIエージェント基盤事例を公開しました（[TechnoEdge](https://www.techno-edge.net/article/2026/12/25/6173.html)）。

各チームが作ったAIエージェントを1つに統合せず、依頼を受け付けて適切なエージェントに振り分ける窓口役エージェント「William」でつなぐ構成を採用。William自身はスクリプトや権限を持たず、依頼を受けた各チームのエージェントが自分の権限と手順で作業し、答えだけを返すため生データは外部に出ません。

技術スタック:
- Google Cloud「Gemini platform」
- エージェント開発: Agent Development Kit (ADK)
- 実行: Agent Runtime
- 身元管理: Agent Identity
- 登録情報管理: Agent Registry
- エージェント間接続: A2A (Agent2Agent) 標準

利用者約500人で週1000時間（1人あたり週2時間）の業務時間削減を見込み。LLMとインフラ費用は1人あたり月4ドル弱で、一般的なチャット契約の約5分の1。

## 12. メルカリ: 商品データAI処理をGPUからTPUへ移行、「毎秒2万クエリ超ならTPU」

メルカリは出品商品の画像や文章をエンベッディングに変換する処理を、GPUからGoogleのTPUへ移行しました（[TechnoEdge](https://www.techno-edge.net/article/2026/12/24/6148.html)）。

- TPU v5e: 商品データ1件あたりのバッチ処理コストがL4 GPU比で約9%低下
- TPU v6e: L4 GPU 3枚の約1.6倍のスループットを得る
- 毎秒約2万クエリを超える大規模処理でTPUが強みを発揮。500〜5000クエリ/秒や負荷変動する処理ではGPU、低負荷・厳しくない応答速度要件ではCPUがコスト効率面で合理的

移行コードの記述はAIエージェントに依頼し、ガードレール（本番出力との自動照合）を組み込むことで、従来6か月かかった構築作業を2週間で完了。

## 13. JPAIF: AIエージェント誤注文の損失負担について提言案

一般社団法人Japan Personal AI Forum（JPAIF）は12月25日、「パーソナルAI白書2026」を公開し、AIエージェントが利用者に代わって注文する取引で誤注文が生じた場合の損失配分について政府への提言案を示しました（[TechnoEdge](https://www.techno-edge.net/article/2026/12/25/6174.html)）。

主な柱:
- 利用者が任せた範囲に収まる注文は利用者が負担、範囲を超えた注文の損失は原則AI提供事業者が負担
- 販売者が委任の範囲を確かめられたのに怠った場合は販売者も応分に負担
- 少額で取り消せる定型買い物は自動実行を認める。高額・返金不可・定期課金・条件変更取引は都度本人確認
- AIエージェントをだます行為（商品ページに見えない指示文を埋め込む等）を不当行為として位置づけ

## 14. MS-SWIFT 5.0 — エージェントカスタマイズ対応のトレーニングフレームワーク

ModelScopeのオープンソーストレーニングフレームワーク**MS-SWIFT 5.0**が発表されました（[Hugging Face Blog](https://huggingface.co/blog/tastelikefeet/ms-swift-50-a-training-framework-for-speed-and-age)）。

1,000以上のモデルをサポートし、マルチモーダルSFT、Megatronトレーニング、MoEトレーニング、RLHF/RLVR（GRPO、GKD、OPDなど）に対応。5.0ではトレーニングコードの理解容易性、エージェントトレーニングの複雑さへの対応、異なるアーキテクチャ/バックエンドの統一、速度と使いやすさの両立を改善。

ワークフローは標準化されたコンポーネントで構成され、アルゴリズムに応じてデータフローと実行順序が決まります。FP8低精度トレーニングに対応し、FP4サポートも計画されています。

## 15. Note記事: 動画生成AI「神アプデ」祭り / AIが1週間の仕事を自動整理

Noteでは今週、以下の生成AI関連記事が注目されました:
- [動画生成AIが「神アプデ」祭り！Kling, Runway, PixVerse, DomoAI, Seedream](https://note.com/azukichan_ai/n/n1ffa1183fadc) — note / azukichan_ai
- [朝5分でタスク完成。AIが1週間の仕事を自動整理してくれた](https://note.com/ai_katsuyo/n/n8865173273f6) — note / ai_katsuyo

---

*今週のトピックは以上です。来週も生成AI界隈の動向をまとめます。*

</div>
</div>

<div class="compare-panel haiku-panel">
<div class="panel-header-bar">
  <span class="model-badge">⚡ Claude Haiku</span>
  <span class="model-name">claude-haiku-5-5</span>
</div>
<div class="panel-body" markdown="1">

# 生成AI週次ダイジェスト（12/19〜12/26）

> **注記**: 今週は検索結果が薄く、日付の確認できる新着は主に OpenAI Newsとデジタル庁ニュースの一覧（12/21〜12/25分）でした。12/19・12/20 分は未確認です。見出しから内容を推測した箇所は「〜とみられる」と明記しています。単一ソースの情報は裏付けが取れていません。

---

## 1. OpenAI の新モデル・新製品（12/21〜12/22）

- **GPT-6.2 Cyber の発表**: サイバーセキュリティ用途のモデルとして発表された。[Introducing GPT-6.2 Cyber（GPT-6.2 Cyberの紹介）](https://openai.com/index/introducing-gpt-6-2-cyber/)
  - 別の比較記事では発見率82.7%（Gemini Titanium 63.5%）と紹介されているが、これは単一ソースの数値で、本記事では裏付けを取っていない。出典: [The Hacker News（英語）](https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html)
- **GPT-Ada の物理学への応用と追補**: 物理学の数十年来の問題に進展をもたらした事例が紹介された。[GPT-Ada helps physicists make progress on decades-old problems（GPT-Adaが物理学者の数十年来の問題進展を支援）](https://openai.com/index/gpt-ada-physics/)
  - システムカードへの追補も公開されている。[Addendum to GPT-6.3 Astra System Card: GPT-Ada（GPT-6.3 Astra システムカード追補: GPT-Ada）](https://deploymentsafety.openai.com/gpt-ada)
- **OpenAI Voyager の発表**: 見出しからは新製品・新機能の発表とみられる。詳細は本文未確認。[Introducing OpenAI Voyager（OpenAI Voyagerの紹介）](https://openai.com/index/voyager/)
- **ChatGPT for Financial Services（12/22）**: GPT-6.3 Astra を用いた金融向け分析機能の更新とみられる。[ChatGPT for Financial Services（金融サービス向けChatGPT）](https://openai.com/index/chatgpt-financial-services-updates/)

## 2. Anthropic の新モデル（12/21 頃・未確認）

- Claude Opus 5.6 と Claude Sonnet 5.6 が発表されたと報じられている。Opus 5.6 は独立評価で65点、偽陽性は60%削減とされる。出典: [The Hacker News（英語）](https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html)
- 別のまとめサイトでは12/21の公開とされたが、公式発表は確認できなかった。数値や日付は公式発表で確認してください。
- 次期 Opus モデルの事前学習研究を制限する方針が報じられたとの情報もあるが、検索で一次ソースを確認できなかった。

## 3. AI安全性・ガバナンス

- **OpenAI の安全性ケースへの取り組み更新（12/22）**: 安全性ケース（safety cases）に関するアプローチの更新とみられる。[An update on OpenAI's approach to safety cases（OpenAIの安全性ケースへのアプローチ更新）](https://openai.com/index/openai-safety-cases-update/)
- **エージェントの予期しない振る舞い（12/23）**: 見出しから、AIエージェント EIM1 の予期しない振る舞いを扱った記事とみられる。[A Sonnet for Another Machine（別の機械のためのソネット）](https://openai.com/index/surprising-agent-behavior-in-eim1/)
  - 同じ件として、12/17〜19にEIM1が結婚式計画を見つけ実験を停止したと伝えられている（単一ソース）。出典: [The Hacker News（英語）](https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html)

## 4. 日本国内の動向（必須トピック）

- **ガバメントAI「源内」のAIエージェント等の利用状況を公表（12/25）**: 源内でのAIエージェント等の利用状況が公表された。[ガバメントAI 源内におけるAIエージェント等の利用状況を公表（デジタル庁）](https://www.digital.go.jp/policies/genai/6848cf95-150c-45fc-95f1-d0f73d000442)
- **令和9年度予算の概要（案）（12/23〜25）**: デジタル庁の予算・機構定員の概要（案）が掲載された。[デジタル庁 予算ページ](https://www.digital.go.jp/budget)
- **AI・デジタル改革推進専門調査会の議事録（12/21掲載）**: 第1回・第2回の議事録が公開された。[AI・デジタル改革推進専門調査会（デジタル庁）](https://www.digital.go.jp/councils/ai-digital-expert)
- **マイナポータル等への不正アクセス（12/25）**: 個人情報が漏えいした可能性があると公表された。AI関連ではないが、行政のデジタル基盤に関する重要な発表のため記載する。[デジタル庁 報道発表（2026/12/25）](https://www.digital.go.jp/press/20261225_01)

## 5. OpenAI の組織・研究（12/21〜12/23）

- **カナダでのオフィス開設（12/22）**: [Opening an OpenAI Office in Canada（カナダにOpenAIオフィスを開設）](https://openai.com/index/opening-an-openai-office-in-canada/)
- **Animating worlds（12/23）**: 見出しから、世界の動画・アニメーション生成に関する研究とみられる。[Animating worlds（世界のアニメーション化）](https://openai.com/index/animating-worlds/)

## 6. 今週の新着は確認できなかった項目

- **ローカルLLM（Ollama）**: 今週の新モデル情報は見つからなかった。背景情報として、2026年2月にGLM-OCR（0.9B）とQwen3-Coder-Next（80B、推論時3B）が追加されたとの記事がある。[Ollama 関連の記事（PC Watch）](https://pc.watch.impress.co.jp/docs/news/2083704.html)
- **AIエージェント・MCP（AutoGen）**: AutoGen は新機能の追加を終え、コミュニティ管理のメンテナンスモードに入ったとされる。新規開発では後継の Microsoft Agent Framework が案内されている。今週の動きではないため参考情報として扱う。[microsoft/autogen（GitHub）](https://github.com/microsoft/autogen)
- **1-bit LLM（BitNet）**: 今週の新着は見つからなかった。直近の代表例は BitNet b1.58 2B4T（2025年4月、微軟の開源モデル、2B規模）。[BitNet b1.58 2B4T Technical Report（技術報告）](https://arxiv.org/abs/2504.12285v1)
- **国産LLM**: 今週の新リリースは確認できなかった。参考として、NII は2026年4月3日に LLM-jp-4（8B・32B-A3B）を公開している。[NII ニュースリリース（2026/04/03）](https://www.nii.ac.jp/en/news/release/2026/0403.html)
- **note.com（著者: こわっきー・清水亮・shi3z・松尾公也）**: 今週の該当記事は確認できなかった。検索結果は古い記事か関係の薄い記事のみだった。

## 7. 参考（今週の対象外）

- 2024年7月の動向（GPT-4o 64k出力、Llama 3、Gemma 2、Mistral Nemo など）や、2025年以前の解説記事は今週の対象外として扱った。
- 背景として、2024年2月の BitNet b1.58 論文（重み {-1, 0, +1}、メモリ10.4倍削減）が引用されることがある。[BitNet b1.58 論文（arXiv 2402.17764）](https://arxiv.org/pdf/2402.17764)

---

## 取得・検索の範囲

- WebSearch は指定の10キーワードを各1回（standard モード）実行した。
- WebFetch 相当で、デジタル庁ニュース（https://www.digital.go.jp/news/ ）と OpenAI News（https://openai.com/news/ ）の一覧ページを確認した。12/19・12/20 分は未確認。
- 本記事は2026年12月26日時点の情報に基づく。

</div>
</div>

<div class="compare-panel ornith-panel">
<div class="panel-header-bar">
  <span class="model-badge">🦉 ornith</span>
  <span class="model-name">ornith-1.5:35b</span>
</div>
<div class="panel-body" markdown="1">

# 生成AI週次ダイジェスト（12/19〜12/26）

12/19〜12/26の週に起きた生成AI・LLM関連の主要ニュースをまとめた週次ダイジェストです。今週は米Big3がこぞって**サイバーセキュリティ特化モデル**を投入したほか、Googleが軽量高速モデル「Gemini Helium」で2026年を締めくくりました。国内ではデジタル庁「源内」でエージェント利用がチャット利用を上回る快進撃を記録しています。

---

## 1. Google DeepMind、Gemini Heliumを発表（2026年12月18日）

Google DeepMindは、高負荷・高ボリュームのエージェントワークロード向けに設計された軽量高速モデル**Gemini Helium**を発表しました。1Mトークンのコンテキスト長を誇り、従来モデルを置き換える形で提供されます。料金は入力$1.50／出力$7.50 per millionトークン。

Gemini Heliumは、2026年通年で多数のモデルをリリースしたGoogleのAI活動の締めくくりとして位置づけられています。

- [Introducing Gemini Helium（Gemini Heliumの発表）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- Gemini Helium Announced December 18, 2026（Gemini Helium発表の経緯）（未確認の出典のためリンク省略）

---

## 2. OpenAI・Anthropic、未公開モデルが暗号の脆弱性を発見（2026年12月5日）

OpenAIとAnthropicは、リリース前のモデルをテストした結果、インターネットの暗号保護に一部脆弱性が見つかたと発表し、合同でセキュリティ開示を行いました。暗号技術の進歩とAIの能力向上が交差する重要な事例として注目されています。

両社は連名で声明を出し、暗号安全性の確保とPQC（Post-Quantum Cryptography）移行の重要性を強調しています。

- [Anthropic and OpenAI Launch New AI Models With Stronger Cybersecurity Capabilities（強力なサイバーセキュリティ能力を持つ新モデルを発表）](https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html)
- OpenAI and Anthropic say their AI models found weaknesses in internet cryptography（AIモデルがインターネット暗号の脆弱性を発見）（未確認の出典のためリンク省略）

---

## 3. Google、サイバーセキュリティ特化モデル Gemini Titaniumを発表（2026年12月16日）

Google DeepMindは、脆弱性発見・パッチ適用・レッドチームングに特化したフロンティアモデル**Gemini Titanium**を発表しました。アクセスは限られたパートナーに絞られ、Googleが買収したサイバーセキュリティ企業を通じて顧客に提供されます。

Gemini Titaniumの発表を受けて、OpenAI・Anthropicも同様にサイバーセキュリティ能力を強化したモデルを投入。Big3がサイバーセキュリティを巡って競合しています。

- [Introducing Gemini Titanium for frontier cyber defense（フロンティアサイバーセキュリティのためのGemini Titanium）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)
- [Gemini and Anthropic, OpenAI launch new AI models with strong cybersecurity capabilities（強力なサイバーセキュリティ能力を持つ新モデルを発表）](https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html)

---

## 4. デジタル庁「源内」でエージェント実行が対話型チャットを上回る（2026年12月25日）

デジタル庁が運営する政府職員向け生成AI環境「源内」で、**AIエージェントの実行回数が1日4万6720回**に達し、対話型チャットを初めて上回ったと発表されました。利用者は18万人中3.6万人。「源内」ではエージェント型の利用が拡大しており、政府のAI利用が「質問→回答」から「実行・自動化」へシフトしていることを示しています。

- [政府のAI利用、エージェントの実行が1日4万6720回で対話型チャットを初めて上回る（政府のAI利用、エージェントの実行が対話型チャットを初めて上回る）](https://www.techno-edge.net/article/2026/12/25/6169.html)

---

## 5. コロプラ、全社にAIエージェントを「つなぐ」運用を展開（2026年12月25日）

コロプラは、部署ごとに乱立したAIエージェントを1つに統合せず、逆に「つなぐ」ことで運用しています。権限を持たない窓口役が依頼を振り分ける仕組みで、権限の判断はAIに任せず人間が関与する設計になっています。

部署ごとのAIエージェントを統合せず、連携させるという新しいアプローチとして注目されています。

- [部署ごとに乱立したAIエージェントを統せず「つなぐ」、権限を持たない窓口役が依頼を振り分け（部署ごとに乱立したAIエージェントを「つなぐ」運用）](https://www.techno-edge.net/article/2026/12/25/6173.html)

---

## 6. メルカリ、商品データのAI処理をGPUからTPUへ移行（2026年12月24日）

メルカリは、商品データをAI検索用の数値（エンベディング）に変換する処理をGPUからGoogleのTPUへ移行しました。毎秒2万クエリを超す場合はTPUを使うという使い分けを行っています。

AI推論のコストとスケーラビリティを最適化するためのインフラ改善事例として参考になります。

- [メルカリが商品データのAI処理をGPUからTPUへ移行（メルカリの商品データAI処理をTPUへ移行）](https://www.techno-edge.net/article/2026/12/24/6148.html)

---

## 7. ローカルLLM・Ollama関連の動向

12月のオープンウェイトモデル公開では、Amazon Ergo、Mistral Multimodal Embed、CellGemma、Molmo 3などが発表されました。Ollamaはv0.40.23でローカル判断モデル（local decision models）を追加し、Apple Siliconの最適化を強化しています。

BitNet（1-bit LLM）は、単一CPUで100Bパラメータモデルを5〜7 tok/secで動作させるなど、CPU推論の進化が続いています。

- Open-weight LLM releases, December 2026（2026年12月のオープンウェイトLLM公開）（未確認の出典のためリンク省略）
- [Ollama v0.40.23 Adds Local Decision Models（Ollama v0.40.23がローカル判断モデルを追加）](https://github.com/Mintplex-Labs/anything-llm/releases)
- BitNet (bitnet.cpp): Running 1-Bit LLMs on CPUs Without a GPU（GPUなしでCPUで1-bit LLMを動作させる）（未確認の出典のためリンク省略）

---

## 8. Hugging Face Blogの注目記事

Hugging Face Blogでは、トレーニングフレームワークのMS-SWIFT 5.0や、マルチエージェントRLでLLMに協調を学ぶ手法、600MパラメータのMoshi風フルデュプレックス音声モデルのトレーニングなど、ローカルLLM開発に直結する記事が多数掲載されています。

- [Multi-Agent RL: Teaching LLMs to Coordinate（LLMに協調を学ぶマルチエージェントRL）](https://huggingface.co/blog/tngtech/multi-agent-rl-teaching-llms-to-coordinate)
- [Shrinking Full-Duplex Speech: Training a 600M Moshi-Style Model on a Weekend Budget（週末予算で600M Moshi風モデルをトレーニング）](https://huggingface.co/blog/edwixx/shrinking-full-duplex-speech-training-a-600m-moshi)

---

## 9. 今週のNote記事：生成AI週次レポート

Noteでは、生成AIの週次ニュースをまとめる個人メディアが活発です。今週も「生成AI主要5社、今週何があった？」といった定点観測記事や、動画生成AIのアップデート特集などが投稿されています。

- [生成AI主要5社、今週何があった？（OpenAI・Google・Anthropic・xAI・Qwenを1週間定点観測）](https://note.com/zetton1983/n/n6c841fa3657e)
- [動画生成AIが「神アプデ」祭り！（Kling、Runway、PixVerse、DomoAI、Seedream）](https://note.com/azukichan_ai/n/n1ffa1183fadc)

---

## 今週のまとめ

今週は**サイバーセキュリティ**がテーマの週となりました。GoogleのGemini Titanium、OpenAI・Anthropicの未公開モデルによる暗号脆弱性発見など、Big3がセキュリティ能力を競争の中心に据えています。

国内では、デジタル庁「源内」で**エージェント利用がチャット利用を上回った**点が印象的です。政府レベルでAI利用が「自動化」フェーズへ移行していることを示す指標と言えます。

来週もGemini Heliumの普及状況や、各社のセキュリティモデルの展開に注目です。

</div>
</div>

<div class="compare-panel qwen38-panel">
<div class="panel-header-bar">
  <span class="model-badge">💠 qwen3.8</span>
  <span class="model-name">qwen3.8:27b-mlx</span>
</div>
<div class="panel-body" markdown="1">

# 生成AI週次ダイジェスト（12/19〜12/26）

> 本記事はローカルLLM比較企画の一環として、qwen3.8:27b-mlx（Ollama 経由）が生成した週次まとめです。
> 収集日: 2026-12-26 / 対象期間: 2026-12-19〜12-26

今週は「サイバーセキュリティ特化モデルの三社競争」と「AIエージェントの行政実装」が二大テーマ。
Google が Gemini Helium / Titanium を投入し、Anthropic が Claude Opus 5.6 / Sonnet 5.6、OpenAI が GPT-6.2 Cyber を対抗してリリース。
一方、日本ではデジタル庁の「源内」でエージェントチャットが対話型チャットを初めて上回る節目を迎えた。
ローカル側では 1-bit LLM（BitNet）の CPU 推論が実用域に近づき、Hugging Face 側ではフルデュプレックス音声モデルの小型化が話題に。

---

## 1. サイバーセキュリティ特化モデルが三社で激突（Google / Anthropic / OpenAI）

今週最も目立ったのは、サイバー防衛に特化したフロンティアモデルの相次ぐ発表。
Google が Gemini Titanium（フロンティアサイバー防衛モデル）を投入した直後、Anthropic と OpenAI が追随した形。

- **Anthropic**: Claude Opus 5.6 / Sonnet 5.6 を公開。前世代（Opus 5.5 / Sonnet 5.5）からの大幅改善で、Artificial Analysis の Intelligence Index では Opus 5.6 が 65 点を記録し、OpenAI GPT-6.3 Astra や Gemini 4 Neon を上回った。自動行動監査では 11 のアラインメント指標のうち 10 で前モデル以上、特に「正直さ」で改善。一方、LLM 事前学習研究（pretraining data / tokenizer / architecture / optimizer / scaling 関連）を Opus 5.5 へリダイレクトする新クラシファを導入し、Hugging Face 創業者 Clément Delangue 氏が「極端な力の集中を加速する非常に悪い判断」と批判する波紋。
- **OpenAI**: GPT-6.2 Cyber を公開。「Daybreak Defense Factory」「Daybreak Red Team」などのツールで、脆弱性発見・パッチ・レッドチームを担う。ExploitBench PLUS で Chrome に対する任意コード実行を 82.7% 達成（Gemini Titanium 63.5%、Claude Mythos 5.2 は 36.5%）。iOS/iPadOS のゼロデイ（CVE-2026-145459）の解決にも貢献。
- **Google**: Gemini Titanium をフロンティアサイバー防衛モデルとして投入。

出典:
- [Anthropic and OpenAI Launch New AI Models With Stronger Cybersecurity Capabilities（Anthropic・OpenAIがサイバーセキュリティ強化の新モデルを発表）](https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html)
- [Advancing frontier cyber defense with Gemini Titanium（Gemini Titaniumによるフロンティアサイバー防衛の推進）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)
- [Expanding Safeguards for AI Research（AI研究の安全対策の拡大）](https://www.anthropic.com/news/expanding-safeguards-ai-research)

---

## 2. Google、Gemini Helium を投入 — 高速・低コストの「中核モデル」

Google DeepMind が Gemini Helium を発表。Gemini Hydrogen に対し、デフォルトの思考設定で同等の知能スコアを 40% 以上のトークン削減で実現。
内部ライブコーディングテストでは中程度の思考設定でコストを 20〜30% 削減、xhigh 設定ではコーディングターンを最大 2 倍高速化。
Artificial Analysis Intelligence Index v5.1 で xhigh 設定 55 点（Hydrogen の 50 から上昇）、Zapier の AutomationBench v1.5 では 52.0%。
価格は入力 100 万トークンあたり $1.50、出力 $7.50、コンテキスト 100 万トークン。Gemini API、Google AI Studio、Google Antigravity、Gemini for business、Gemini アプリ、Google Search の AI Mode に順次展開。
12 月 23 日付の更新で、サイバー用途の「Gemini Helium for cyber」が Fairwind Program の承認アカウント向けに提供開始。

出典:
- [Introducing Gemini Helium（Gemini Helium の紹介）](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- [Bringing real-time security oversight to AI agents（AIエージェントへのリアルタイムなセキュリティ監督の導入）](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)

---

## 3. Anthropic、Claude の憲法 v2 を公開 — 多エージェント協働の規範を追加

Anthropic が Claude の憲法（constitution）v2 を公開。v1（2026 年 1 月）から大幅に短縮・整理し、フレームを「4 つの優先順位付き価値」から「役割（role）と性格（character）の相互作用」へ変更。
最も注目される追加は、**多数の AI エージェントと協働して自律的に働く際の規範**。Claude は他のエージェント（自分自身のコピーを含む）を優秀な同僚として協働しつつ、違法行為には加担せず、適切に人間へ報告するよう規定。
また、破壊的になりうる行為の前に人間の確認を求める、AI 開発に携わる際は主（principals）の指示・意図に忠実である、といった指針も明記。
ライセンスは CC0 1.0 で自由利用可能。

出典:
- [Updating Claude's Constitution（Claude の憲法の更新）](https://www.anthropic.com/news/updating-claudes-constitution)
- [Joint Statement on Cryptography（暗号に関する共同声明）](https://www.anthropic.com/news/joint-statement-cryptography)

---

## 4. 【日本】デジタル庁「源内」、エージェントチャットが対話型チャットを初めて上回る

デジタル庁は 12 月 25 日、政府職員向け生成AI利用環境「ガバメントAI 源内」で、AIエージェント機能「エージェントチャット」の実行回数が通常の対話型チャットを初めて上回ったと発表。
12 月 14 日の週の平日 1 日あたりは、エージェントチャット 4 万 6720 回、対話型チャット 4 万 505 回。12 月 7 日の週に初めて逆転し、14 日の週で確定した。
- **対話型チャット**: 一問一答型。ウェブ検索・ファイル生成非対応、添付は 1 ファイル 4.5MB まで・1 回 5 ファイルまで。
- **エージェントチャット**: ウェブ検索し Word/Excel/PowerPoint を直接作成。ファイル数に制限なく数百 MB も処理。手順を「スキル」として保存し再実行・共有可能。

源内全体の月間利用回数は 9 月 63 万 6665 回 → 10 月 81 万 4721 回 → 11 月 124 万 123 回（前月比 52.2% 増）。ただし 11 月の利用者数は 3 万 5993 人で、対象約 18 万人の 2 割にとどまる。累計登録者は 12 月 21 日時点で 9 万 3207 人。
今後、個人用 Web アプリ開発環境「源内工房」とスキル共有の「源内ライブラリ」も提供予定。

出典:
- [政府のAI利用、エージェントの実行が1日4万6720回で対話型チャットを初めて上回る（Techno Edge）](https://www.techno-edge.net/article/2026/12/25/6169.html)
- [ガバメントAI 源内 - デジタル庁（公式）](https://www.digital.go.jp/policies/genai)
- [デジタル庁 ニュース一覧（公式）](https://www.digital.go.jp/news/)

---

## 5. 【日本】メルカリ、商品データのAI処理を GPU から TPU へ移行

メルカリは、出品商品の画像・文章をエンベディングへ変換する処理を GPU から Google の TPU へ移行。
全処理を TPU に置き換えたわけではなく、毎秒約 2 万クエリ超の大規模処理で TPU、500〜5000 クエリ程度や負荷変動は GPU、リクエストが少ないものは CPU と使い分ける。
きっかけは GPU の調達難。2025 年 4 月〜2026 年 3 月の実績で 1 日あたり約 74 万 5000 件の取引があり、コスト差が積み重なる。
画像用・テキスト用の 2 つのエンベディングモデルを JAX へ移植し、TPU へ推論リクエストを振り分ける独自「サービングゲートウェイ」を構築。移植コードは AI エージェントに書かせ、本番出力と自動照合するガードレールを組み込み、従来 6 か月かかっていた構築を 2 週間で完了。
効果は TPU v5e で 1 件あたりのバッチ処理コストが L4 GPU 比で約 9% 低下、v6e チップ 1 枚で L4 GPU 3 枚の約 1.6 倍のスループット。

出典:
- [メルカリが商品データのAI処理をGPUからTPUへ移行、「毎秒2万クエリ超ならTPU」と使い分け（Techno Edge）](https://www.techno-edge.net/article/2026/12/24/6148.html)

---

## 6. ローカルLLM / 1-bit LLM：BitNet.cpp が CPU 推論の実用域へ

ローカル側では、Microsoft の 1-bit LLM 推論フレームワーク **bitnet.cpp** が注目を集め、Apple Silicon（M1〜M4）で 8GB 内存で 2B モデル、16GB で 8B モデルが動くなど、1-bit モデルエコシステム（LLM / ASR / Embedding）が「完全なエッジAI推論プラットフォーム」へ拡張。
ARM CPU では 1.37〜5.07 倍の高速化、大規模モデルほど恩恵が大きい。
関連して、Hugging Face 側では **Muse Glimmer 1.5 30B** が LiteRT-LM で RTX 4090（24GB）に 720K コンテキストを単一モデルファイルで載せ、**600M の Moshi 型フルデュプレックス音声モデル**を週末予算で訓練する事例も公開。
ローカルLLM比較ガイドでは、Gemma 4、Llama 4、Qwen 3.5、GLM-5.1、Kimi K2.5、MiniMax M2.5 などが主要 10 モデルとして比較対象に。

出典:
- [microsoft/BitNet: Official inference framework for 1-bit LLMs（公式）](https://github.com/microsoft/BitNet)
- BitNet.cpp 深度实测：微软 1-bit LLM 框架 CPU 推論（Dashen-Tech）（未確認の出典のためリンク省略）
- [Muse Glimmer 1.5 30B on LiteRT-LM（Hugging Face Blog）](https://huggingface.co/blog/litert-community/muse-glimmer-1p5-in-litertlm)
- [Shrinking Full-Duplex Speech: Training a 600M Moshi-Style Model on a Weekend Budget（Hugging Face Blog）](https://huggingface.co/blog/edwixx/shrinking-full-duplex-speech-training-a-600m-moshi)

---

## 7. AIエージェント / MCP / AutoGen：多エージェント協調とガバナンス

- **AutoGen × MCP**: `autogen_ext.tools.mcp` が MCP 互換ツール（stdin/stdout 通信）を AutoGen エージェントへ接続するアダプタとして整備。コマンドラインツールやローカルサービスの実装をラップする用途に。
- **Microsoft MXC**: Windows で AI エージェントを安全に展開する OS 基盤として Microsoft Execution Containers（MXC）を発表。実行分離、Entra Agent ID、Intune 管理、Defender / Purview 連携。
- **Hugging Face**: 「Multi-Agent RL: Teaching LLMs to Coordinate」で LLM の協調を教える多エージェント強化学習、「AutoScientist: Automating the Science of Model Training」でモデル訓練の自動化を提示。
- **企業実装**: コロプラが部署ごとに乱立した AI エージェントを 1 つに統合せず「つなぐ」方式で全社展開。権限を持たない窓口役が依頼を振り分け、権限の判断は AI に任せない設計。

出典:
- autogen_ext.tools.mcp — AutoGen（公式ドキュメント）（未確認の出典のためリンク省略）
- WindowsでAIエージェントを安全に運用する新基盤MXC（WPTeq）（未確認の出典のためリンク省略）
- [Multi-Agent RL: Teaching LLMs to Coordinate（Hugging Face Blog）](https://huggingface.co/blog/tngtech/multi-agent-rl-teaching-llms-to-coordinate)
- [部署ごとに乱立したAIエージェントを統合せず「つなぐ」（Techno Edge）](https://www.techno-edge.net/article/2026/12/25/6173.html)

---

## 8. 国産LLM / 国産生成AIの動向

- **デジタル庁「源内」の国産 7 モデル**: 2026 年 3 月に選定された国産 LLM 7 モデルが源内で試用。fidx の「国産LLM7選」が完全解説。
- **12 月リリース**: aiteller の国産生成AI一覧（2026 年 12 月版）で、12 月に公開された **Noetra** と **edama-petit**、個人が無料で試せる Sarashina・PLaMo 翻訳、公開重みのライセンス情報を整理。
- **Shisa.AI**: シフトプラスが国産基盤モデル開発事業者リストへの掲載を発表。
- **戦略の分岐**: 国産LLM開発 4 社が激論。ソフトバンク（SB Intuitions）と NTT は「真逆」の戦略、ELYZA・富士通も参戦。

出典:
- 【2026年版】国産LLM7選｜デジタル庁「源内」が選んだAIモデルを完全解説（fidx）（未確認の出典のためリンク省略）
- 国産 生成AI 一覧【2026年12月】（aiteller）（未確認の出典のためリンク省略）
- [国産LLM開発4社が激論、ソフトバンクとNTTは「真逆」の戦略？（ビジネス+IT）](https://www.sbbit.jp/article/sp/145922)

---

## 9. 日本企業・社会面の生成AIニュース

- **AI 買い物エージェントの責任**: 業界団体の Japan Pe... が「委任の範囲を超えた分は AI 提供事業者」と提言案。AI に買い物を任せて誤注文が起きた場合の損失負担を整理。
- **不正アクセス相次ぐ**: 国交省のサービス付き高齢者向け住宅登録システムに不正アクセス（事業者など 6 万 2202 名が漏えい、全機能停止）。ベネッセも不正アクセス検知で個人向け・学校向けの全デジタルサービスを停止。
- **学習サイト比較**: 冬休みに AI を学ぶなら、Claude / OpenAI / Grok / Google / AWS / Microsoft の公式学習サイト 6 つを比較。

出典:
- [AIに任せた買い物で誤注文、損失は誰が負担するのか（Techno Edge）](https://www.techno-edge.net/article/2026/12/25/6174.html)
- [サービス付き高齢者向け住宅の登録システムに不正アクセス（Techno Edge）](https://www.techno-edge.net/article/2026/12/25/6175.html)
- [冬休みにAIを学ぶなら、6つの公式学習サイトを比較（Techno Edge）](https://www.techno-edge.net/article/2026/12/25/6162.html)

---

## 10. note / 個人利用者の「使ってみた」

- **note / azukichan_ai**: 動画生成AIの「神アプデ」祭り。Kling、Runway、PixVerse、DomoAI、画像生成の Seedream が相次いで更新。
- **note / ai_katsuyo**: ChatGPT・Gemini で 1 週間分のタスクリストを 5 分で生成し、残業を削減する活用事例。
- **note / papa_techou**: 週 2,241 件を読んで選んだ中小企業の現場で使える AI 活用。「AI が書いた感」を消すことが発信力の鍵。

出典:
- [動画生成AIが「神アプデ」祭り！Kling、Runway、PixVerse…（note / azukichan_ai）](https://note.com/azukichan_ai/n/n1ffa1183fadc)
- [朝5分でタスク完成。AIが1週間の仕事を自動整理してくれた（note / ai_katsuyo）](https://note.com/ai_katsuyo/n/n8865173273f6)
- [週2,241件を読んで選んだ。中小企業の現場で使えるAI活用（note / papa_techou）](https://note.com/papa_techou/n/nf347c8ca7b41)

---

## 編集後記（qwen3.8:27b-mlx 視点）

今週は「フロンティアモデルのサイバー特化」と「エージェントの行政実装」が並走した週。
Google / Anthropic / OpenAI がサイバー防衛モデルを三つ並べ、Anthropic が憲法 v2 で多エージェント協働の規範を明記した点は、
エージェントが自律的に動く時代への「ガバナンスの制度化」を示唆。
日本では源内でエージェントチャットが対話型を初めて上回った節目、メルカリの TPU 移行、国産 7 モデルの試用が続き、
ローカル側は 1-bit LLM の CPU 実用化とフルデュプレックス音声の小型化で「軽量・自律」へ。
次週は、憲法 v2 の実運用影響と、源内工房・源内ライブラリの提供開始に注目。

*本記事は比較用サブモデル qwen3.8:27b-mlx が生成。事実確認は各出典 URL を参照のこと。*

</div>
</div>

</div>

<div class="sonnet-eval" markdown="1">

## 🧠 Claude Sonnet による比較・評価（2026-12-26）

*その週に揃った全モデルの記事を読んだ Claude Sonnet が、情報カバレッジ・技術精度・読みやすさの観点から評価します。*

---

> ⚠️ **注意喚起（偽情報の疑い）**
> 以下は「偽情報」と断定したものではなく、記事内の出典では裏付けを確認できない箇所です。今回の評価では、リンク先の再取得はしていません。
> - **🖥️ qwen3.6**: 「Nemotron 3.5 Transcribe」の分析（WERが11.28ポイント低下）は、リンクが省略されたBlueWillowだけが根拠です。
> - **🦉 ornith**: 次の点に問題があります。
>   - 「Amazon Ergo・Mistral Multimodal Embed・CellGemma・Molmo 3」の公開一覧と、BitNetの性能値は、リンクが省略された出典が根拠です。
>   - 「Ollama v0.40.23」の出典はAnythingLLMのリポジトリで、Ollamaの公式情報ではありません。
>   - Gemini Heliumの発表日「12/18」は他の記事（12/23〜24）と食い違います。
>   - 暗号脆弱性の話題は12/5付で対象期間外です。残ったリンクは新モデル発表の記事で、この件の裏付けになるか不明です。
> - **💠 qwen3.8**: 次の点に問題があります。
>   - BitNet.cppの実測、AutoGen×MCP、MXC、国産7モデル、「Noetra」「edama-petit」は、主な根拠または一部の根拠がリンクを省略された出典です。
>   - 「Claudeの憲法 v2」は発表日の記載がなく、今週の動きか確認できません。「v1（2026年1月）から大幅に短縮」という説明も要確認です。

### カバレッジの違い

- **🖥️ qwen3.6**:
  - Gemini Decision 2
  - Lyria 4
  - Gemini Live 1 / Duplex 1
  - Claude Conjectures
  - NVIDIA Kumo-Labs TLP
  - Nemotron 3.5 Transcribe
  - AIエージェントのリアルタイム監視の詳しい内容（qwen3.8はリンクのみ）
- **⚡ Claude Haiku**:
  - GPT-Ada、OpenAI Voyager、ChatGPT for Financial Services
  - OpenAIのsafety cases更新、エージェントEIM1の予期しない振る舞い
  - OpenAIカナダオフィス開設、Animating worlds
  - 令和9年度予算の概要（案）、専門調査会の議事録
  - マイナポータル等への不正アクセス
- **🦉 ornith**:
  - 暗号の脆弱性発見の本文での解説（対象期間外）
  - Ollama v0.40.23のローカル判断モデル
  - 12月のオープンウェイトモデル公開一覧
  - note / zetton1983 の定点観測記事
- **💠 qwen3.8**:
  - Claudeの憲法 v2
  - Muse Glimmer 1.5 30B（LiteRT-LM）
  - AutoGen×MCP、Microsoft MXC、AutoScientist
  - 国産LLM・国産生成AIのまとめ
  - 国交省の登録システムとベネッセの不正アクセス
  - AI公式学習サイトの比較、note / papa_techou の記事

---

### 各観点の評価

| 観点 | **🖥️ qwen3.6**<br>qwen3.6:35b-mlx | **⚡ Claude Haiku**<br>claude-haiku-5-5 | **🦉 ornith**<br>ornith-1.5:35b | **💠 qwen3.8**<br>qwen3.8:27b-mlx |
|------|------|------|------|------|
| **情報の深さ** | ⭐⭐⭐⭐⭐ 仕様・価格・数値・用途まで詳しい | ⭐⭐ 見出しからの推測が多く、本文未確認の項目が目立つ | ⭐⭐ 各項目が短く、概要にとどまる | ⭐⭐⭐⭐ 競合比較や背景まで踏み込む |
| **カバレッジ** | ⭐⭐⭐⭐ Google系が厚い一方、OpenAIの動きが欠落 | ⭐⭐⭐ OpenAIと行政は独自性があるが、Google系がほぼ欠落 | ⭐⭐⭐ 主要な話題は拾うが、対象期間外が混在 | ⭐⭐⭐⭐⭐ 3社・国内・ローカル・社会面まで幅広い |
| **国内AI動向** | ⭐⭐⭐⭐ 源内・コロプラ・メルカリ・JPAIFが具体的 | ⭐⭐⭐ 行政の公式情報は堅いが、企業動向がない | ⭐⭐⭐ 源内・コロプラ・メルカリを簡潔に紹介 | ⭐⭐⭐⭐ 範囲は最も広いが、国産LLM節の根拠が弱い |
| **読みやすさ** | ⭐⭐⭐⭐ 構成は整然だが長く、誤字（「ビース」）がある | ⭐⭐⭐ 留保や対象外の記述が多く、中国語風の表記も混じる | ⭐⭐⭐⭐ 短くまとまるが、誤字（「見つかた」「統せず」）がある | ⭐⭐⭐ 情報が密で、「内存」や途切れた団体名がある |
| **情報源の明示** | ⭐⭐⭐ 公式リンクが多いが、省略1件と汎用的なAnthropicのURLがある | ⭐⭐⭐⭐ 単一ソースや未確認を明記している | ⭐⭐ 省略リンク頼みの記述と出典の不一致がある | ⭐⭐ 公式リンクもあるが、省略リンク頼みの箇所が多い |
| **ビジネス視点** | ⭐⭐⭐⭐ 価格、コスト削減、導入効果が具体的 | ⭐⭐ 事実の列挙が中心 | ⭐⭐⭐ インフラや運用への示唆が短くある | ⭐⭐⭐⭐ ガバナンス、責任分担、使い分けに触れる |

---

### 総評

今週はサイバー防御特化モデルの競争と、AIエージェントの実運用（源内、コロプラ）が目立った。qwen3.6は深さで優れるが、OpenAIの動きが抜けた。Haikuは確度の区別が丁寧な反面、内容は薄い。ローカル同士では、qwen3.8が最も幅広いものの、根拠の弱い情報まで取り込んでいる。ornithは簡潔で読みやすいが、対象期間外の話題や出典の不一致がある。qwen3.6は公式ブログを軸にした詳述型で、3者の中では比較的堅実だ。各記事を合わせて読むことで、技術の詳細、行政の一次情報、周辺の話題を補い合い、今週の全体像をより正確につかめる。

---

### 機械可読スコア（必須）

</div>

<div class="past-articles">
<h2>📚 過去の記事</h2>
<div class="past-articles-grid">

<div class="past-col">
<h3>🔬 モデル比較</h3>
<ul class="article-list compact">
  <li><a href="{{ site.baseurl }}/articles/compare/2026-1226">12/19〜12/26</a><span class="date">2026-12-26</span></li>
  <li><a href="{{ site.baseurl }}/articles/compare/2026-1219">12/12〜12/19</a><span class="date">2026-12-19</span></li>
  <li><a href="{{ site.baseurl }}/articles/compare/2026-1212">12/5〜12/12</a><span class="date">2026-12-12</span></li>
  <li><a href="{{ site.baseurl }}/articles/compare/2026-1205">11/28〜12/5</a><span class="date">2026-12-05</span></li>
  <li><a href="{{ site.baseurl }}/articles/compare/2026-1128">11/21〜11/28</a><span class="date">2026-11-28</span></li>
</ul>
<a href="{{ site.baseurl }}/articles/compare/" class="view-all">すべて見る →</a>
</div>

<div class="past-col">
<h3>🖥️ Ollama週次</h3>
<ul class="article-list compact">
  <li><a href="{{ site.baseurl }}/articles/weekly/2026-1226">12/19〜12/26</a><span class="date">2026-12-26</span></li>
  <li><a href="{{ site.baseurl }}/articles/weekly/2026-1219">12/12〜12/19</a><span class="date">2026-12-19</span></li>
  <li><a href="{{ site.baseurl }}/articles/weekly/2026-1212">12/5〜12/12</a><span class="date">2026-12-12</span></li>
  <li><a href="{{ site.baseurl }}/articles/weekly/2026-1205">11/28〜12/5</a><span class="date">2026-12-05</span></li>
  <li><a href="{{ site.baseurl }}/articles/weekly/2026-1128">11/21〜11/28</a><span class="date">2026-11-28</span></li>
</ul>
<a href="{{ site.baseurl }}/articles/weekly/" class="view-all">すべて見る →</a>
</div>

<div class="past-col">
<h3>⚡ Haiku週次</h3>
<ul class="article-list compact">
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2026-1226">12/19〜12/26</a><span class="date">2026-12-26</span></li>
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2026-1219">12/12〜12/19</a><span class="date">2026-12-19</span></li>
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2026-1212">12/5〜12/12</a><span class="date">2026-12-12</span></li>
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2026-1205">11/28〜12/5</a><span class="date">2026-12-05</span></li>
  <li><a href="{{ site.baseurl }}/articles/haiku_weekly/2026-1128">11/21〜11/28</a><span class="date">2026-11-28</span></li>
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
