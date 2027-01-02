# ai_news — 生成AI最新情報ダイジェスト

**🌐 公開サイト（GitHub Pages）: https://masauehr.github.io/ai_news/**  
**🌐 公開サイト（xrea）: https://uehr.net/ai_news/** （※テスト公開のみ。自動デプロイは未接続で 2026-06-13 の内容で停止中。運用は GitHub Pages 側を正とする）

> 詳しい運用マニュアルは [ai-news.md](./ai-news.md) を参照。  
> xrea 公開の仕組みは [xrea-pages マニュアル](../pc_docs/manuals/automation/xrea-pages.md) を参照（※テスト検証時のみ利用。現在は非運用）。

## クイックリンク

| | リンク |
|---|---|
| 🌐 公開サイト（GitHub Pages） | https://masauehr.github.io/ai_news/ |
| 🌐 公開サイト（xrea） | https://uehr.net/ai_news/ （※テスト公開のみ・非運用） |
| 📰 Ollama週次まとめ | https://masauehr.github.io/ai_news/articles/weekly/ |
| ⚡ Haiku週次まとめ | https://masauehr.github.io/ai_news/articles/haiku_weekly/ |
| 🔬 モデル比較 | https://masauehr.github.io/ai_news/articles/compare/ |
| 📅 月次まとめ一覧 | https://masauehr.github.io/ai_news/articles/monthly/ |
| ⚙️ 収集・生成仕様 | [SPEC.md](./SPEC.md) |

---

## 概要

生成AI（LLM・画像生成・マルチモーダル等）に関する最新情報を、
週次・月次で自動収集・要約してGitHubで公開するプロジェクト。

## プロジェクト構成

```
ai_news/
├── README.md                         # このファイル（最新記事一覧）
├── SPEC.md                           # 情報収集・記事生成の仕様
├── articles/
│   ├── weekly/YYYY-MMDD.md          # Ollama 週次記事（qwen3.6、土曜 09:00 自動生成）
│   ├── weekly_ornith/YYYY-MMDD.md   # 比較用サブモデル記事（ornith-1.5:35b、土曜 10:00）
│   ├── weekly_muse/YYYY-MMDD.md     # 比較用サブモデル記事（muse-glimmer-1.5、土曜 11:00）【2026-12-23 nemotron と交代。旧 weekly_nemotron/ は〜12/19分を残置】
│   ├── weekly_qwen38/YYYY-MMDD.md   # 比較用サブモデル記事（qwen3.8:27b-mlx、土曜 12:00）
│   ├── haiku_weekly/YYYY-MMDD.md    # Haiku 週次記事（土曜 13:00 自動生成）
│   ├── compare/YYYY-MMDD.md         # モデル比較ページ（13:00 以降 自動生成／全モデル横断）
│   └── monthly/YYYY-MM.md           # 月次まとめ（第1土曜 自動生成）
└── scripts/
    ├── local_agent.py               # Ollama エージェント（09:00 / 比較用サブモデルも兼用）
    ├── haiku_agent.py               # Claude Haiku エージェント（13:00 実行）
    ├── generate_compare.py          # 比較ページ生成スクリプト
    ├── fetch_news.py                # BeautifulSoup 事前スクレイピング
    ├── run_ai_news.sh               # Ollama 実行スクリプト（launchd、AI_NEWS_VARIANT対応）
    ├── run_ai_news_haiku.sh         # Haiku 実行スクリプト（launchd）
    ├── com.user.ai_news.plist       # launchd 設定（土曜 09:00 qwen3.6）
    ├── com.user.ai_news_ornith.plist    # launchd 設定（土曜 10:00 ornith）
    ├── com.user.ai_news_muse.plist      # launchd 設定（土曜 11:00 muse）※旧 nemotron は 2026-12-23 に停止
    ├── com.user.ai_news_qwen38.plist    # launchd 設定（土曜 12:00 qwen3.8）
    └── com.user.ai_news_haiku.plist # launchd 設定（土曜 13:00 Haiku）
```

### ファイル役割と更新方法

| ファイル | 役割 | 更新方法 | 更新頻度 |
|---|---|---|---|
| `articles/weekly/YYYY-MMDD.md` | Ollama 週次まとめ（qwen3.6） | **自動生成**（09:00） | 毎週土曜 |
| `articles/weekly_ornith/YYYY-MMDD.md` | 比較用サブモデル（ornith-1.5:35b） | **自動生成**（10:00） | 毎週土曜 |
| `articles/weekly_muse/YYYY-MMDD.md` | 比較用サブモデル（muse-glimmer-1.5。2026-12-23に nemotron-3.5-lightning と交代） | **自動生成**（11:00） | 毎週土曜 |
| `articles/weekly_qwen38/YYYY-MMDD.md` | 比較用サブモデル（qwen3.8:27b-mlx） | **自動生成**（12:00） | 毎週土曜 |
| `articles/haiku_weekly/YYYY-MMDD.md` | Haiku 週次まとめ | **自動生成**（13:00） | 毎週土曜 |
| `articles/compare/YYYY-MMDD.md` | モデル比較ページ（その週の全モデル） | **自動生成**（13:00以降） | 毎週土曜 |
| `articles/monthly/YYYY-MM.md` | 月次まとめ | **自動生成** | 毎月第1土曜 |
| `README.md` | 記事一覧・プロジェクト概要 | 手動 or 自動更新 | 記事追加時 |

---

## 事前収集（agent_orchestrator 連携・任意）

Haiku 週次まとめ（`run_ai_news_haiku.sh`）は、生成前に
[agent_orchestrator](../agent_orchestrator/) の `ai_news_prefetch` パイプラインで
「検索 → 本文取得 → ローカルLLM(Ollama)で圧縮要約」を実行し、Haiku には生スクレイプ
ではなくそのサマリ（`var/prefetch_*.txt`）を渡す。目的は Haiku に渡す入力トークン
（＝サブスク利用枠）の削減。

- agent_orchestrator が無い／失敗した場合は `fetch_news.py` の生スクレイプに
  自動フォールバックするため、単体でも動作する
- 全 LLM 呼び出しは `agent_orchestrator/var/ledger.jsonl` に計測記録される
- 設計・進捗は agent_orchestrator の `docs/STATUS.md` を参照
- `run_ai_news_haiku.sh` は本リポジトリの .gitignore でローカル専用扱い（未コミット）

---

## 最新記事

<!-- 自動更新される記事一覧 -->

### 週次まとめ（Ollama / qwen3.6:35b-mlx）

- [5/30〜6/6](./articles/weekly/2026-0606.md)
- [5/23〜5/30](./articles/weekly/2026-0530.md)
- [5/25〜5/31](./articles/weekly/2026-0525.md)
- [5/18〜5/24](./articles/weekly/2026-0518.md)
- [5/11〜5/17](./articles/weekly/2026-0511.md)
- [5/4〜5/10](./articles/weekly/2026-0504.md)
- [4/27〜5/3](./articles/weekly/2026-0427.md)
- [4/21〜4/27](./articles/weekly/2026-0421.md)
- [4/14〜4/20](./articles/weekly/2026-0420.md)
- [4/13〜4/19](./articles/weekly/2026-0413.md)
- [4/6〜4/12](./articles/weekly/2026-0406.md)
- [3/30〜4/5](./articles/weekly/2026-0330.md)
- [3/23〜3/29](./articles/weekly/2026-0323.md)

<!-- articles/weekly/ のファイルへのリンクがここに追加される -->

### Haiku週次まとめ（Claude Haiku）

- [12/26〜1/2](./articles/haiku_weekly/2027-0102.md)
- [12/19〜12/26](./articles/haiku_weekly/2026-1226.md)
- [12/12〜12/19](./articles/haiku_weekly/2026-1219.md)
- [12/5〜12/12](./articles/haiku_weekly/2026-1212.md)
- [11/28〜12/5](./articles/haiku_weekly/2026-1205.md)
- [11/21〜11/28](./articles/haiku_weekly/2026-1128.md)
- [11/14〜11/21](./articles/haiku_weekly/2026-1121.md)
- [11/7〜11/14](./articles/haiku_weekly/2026-1114.md)
- [10/31〜11/7](./articles/haiku_weekly/2026-1107.md)
- [10/24〜10/31](./articles/haiku_weekly/2026-1031.md)
- [10/17〜10/24](./articles/haiku_weekly/2026-1024.md)
- [10/10〜10/17](./articles/haiku_weekly/2026-1017.md)
- [10/3〜10/10](./articles/haiku_weekly/2026-1010.md)
- [9/26〜10/3](./articles/haiku_weekly/2026-1003.md)
- [9/19〜9/26](./articles/haiku_weekly/2026-0926.md)
- [9/5〜9/12](./articles/haiku_weekly/2026-0912.md)
- [8/29〜9/5](./articles/haiku_weekly/2026-0905.md)
- [8/22〜8/29](./articles/haiku_weekly/2026-0829.md)
- [8/8〜8/15](./articles/haiku_weekly/2026-0815.md)
- [8/1〜8/8](./articles/haiku_weekly/2026-0808.md)
- [7/25〜8/1](./articles/haiku_weekly/2026-0801.md)
- [7/18〜7/25](./articles/haiku_weekly/2026-0725.md)
- [7/11〜7/18](./articles/haiku_weekly/2026-0718.md)
- [7/6〜7/13](./articles/haiku_weekly/2026-0713.md)
- [6/27〜7/4](./articles/haiku_weekly/2026-0704.md)
- [6/20〜6/27](./articles/haiku_weekly/2026-0627.md)
- [6/13〜6/20](./articles/haiku_weekly/2026-0620.md)
- [6/7〜6/14](./articles/haiku_weekly/2026-0614.md)
- [6/6〜6/13](./articles/haiku_weekly/2026-0613.md)
- [5/30〜6/6](./articles/haiku_weekly/2026-0606.md)
- [5/23〜5/30](./articles/haiku_weekly/2026-0530.md)
- [5/25〜5/31](./articles/haiku_weekly/2026-0525.md)
<!-- articles/haiku_weekly/ のファイルへのリンクがここに追加される -->

### Haiku月次まとめ（Claude Haiku）

- [2027年1月](./articles/haiku_monthly/2027-01.md)
- [2026年12月](./articles/haiku_monthly/2026-12.md)
- [2026年11月](./articles/haiku_monthly/2026-11.md)
- [2026年10月](./articles/haiku_monthly/2026-10.md)
- [2026年9月](./articles/haiku_monthly/2026-09.md)
- [2026年6月](./articles/haiku_monthly/2026-06.md)
<!-- articles/haiku_monthly/ のファイルへのリンクがここに追加される -->

### モデル比較（qwen3.6 vs Haiku ＋ ローカルモデル ornith / muse / qwen3.8）

> **2026-12-23 変更:** 比較用サブモデルの nemotron-3.5-lightning を muse-glimmer-1.5 と交代（Sonnet 評価の平均が全29週で最下位＝★2.21、2位は★3.26。ローカルLLM追加検証でも下位）。
> あわせて比較ページを「主2枚＋追加モデルを縦積み」から **全モデルを同じ2列グリッドに並べる** 形に変更し、weather_digest と揃えた。

- [5/30〜6/6](./articles/compare/2026-0606.md)（Claude Sonnet 評価付き）
- [5/23〜5/30](./articles/compare/2026-0530.md)
- [5/25〜5/31](./articles/compare/2026-0525.md)

<!-- articles/compare/ のファイルへのリンクがここに追加される -->

### 月次まとめ（Ollama）

- [2026年6月](./articles/monthly/2026-06.md)
- [2026年5月](./articles/monthly/2026-05.md)
- [2026年4月](./articles/monthly/2026-04.md)

### 月次比較（Ollama vs Haiku）

- [2026年6月](./articles/compare/monthly-2026-06.md)（Claude Sonnet 評価付き）

<!-- articles/monthly/ のファイルへのリンクがここに追加される -->

### トピックス（臨時・深掘りレポート）

週次・月次とは別に、特定テーマを深掘りする単発レポート。

- [1ビットLLM — メモリ14分の1・8倍速推論の衝撃](./articles/topics/2026-04-06_1bit-llm.md)（2026-04-06）
- [MCP（Model Context Protocol） — AIエージェントの「配管工事」が業界標準へ](./articles/topics/2026-04-06_mcp.md)（2026-04-06）

<!-- articles/topics/ のファイルへのリンクがここに追加される -->

---

## 自動実行システム

macOS の launchd が `scripts/run_ai_news.sh` を呼び出し、
**Ollama のローカルLLM（tool calling）** が情報収集から記事生成・git push までを自動実行する。

### スケジュール

| タイミング | 内容 |
|---|---|
| 毎週土曜 09:00 JST | Ollama（qwen3.6:35b-mlx）が週次記事を自動生成・git push |
| 毎月第1土曜 09:00 JST | 上記に加えて月次まとめも生成 |
| 毎週土曜 10:00 JST | 比較用サブモデル（ornith-1.5:35b）が同じ週の記事を `weekly_ornith/` に生成・git push |
| 毎週土曜 11:00 JST | 比較用サブモデル（muse-glimmer-1.5）が同じ週の記事を `weekly_muse/` に生成・git push |
| 毎週土曜 13:00 JST | Claude Haiku が同じ週の記事を別ファイルに生成 → その週に揃った全モデルの比較ページを自動作成 → Claude Sonnet が全モデルを評価 |

### 使用モデル

| 実行 | モデル | 種別 |
|---|---|---|
| 09:00 | `qwen3.6:35b-mlx` | Ollama ローカルLLM（デフォルト） |
| 10:00 | `ornith-1.5:35b` | Ollama ローカルLLM（比較用サブモデル） |
| 11:00 | `muse-glimmer-1.5` | Ollama ローカルLLM（比較用サブモデル。要 Ollama v0.40.25 以上） |
| 13:00 | `claude-haiku-5-5`（2026-12-23〜。それ以前は 4.5） | Anthropic API（Claude Haiku） |
| 13:00（比較評価） | `sonnet`（CLIエイリアス＝最新Sonnet。2026-12-23時点で 5.6） | Claude Code CLI（サブスク） |

```bash
# 一時的にモデルを変更して実行
AI_NEWS_MODEL=qwen3.6:27b-mlx bash ~/projects/ai_news/scripts/run_ai_news.sh

# 常用モデルを変更する場合は com.user.ai_news.plist の EnvironmentVariables に追記:
# <key>AI_NEWS_MODEL</key>
# <string>qwen3.6:27b-mlx</string>
```

| モデル | サイズ | 特徴 |
|---|---|---|
| `qwen3.6:35b-mlx` | 21GB | **デフォルト**。品質優先 |
| `qwen3.6:27b-mlx` | 19GB | 速度優先（品質も十分） |
| `gemma4:31b-mlx` | 20GB | 代替候補 |

### 手動実行

```bash
# Ollama 版（09:00 相当）を今すぐ実行
bash ~/projects/ai_news/scripts/run_ai_news.sh

# Haiku 版（13:00 相当）を今すぐ実行
bash ~/projects/ai_news/scripts/run_ai_news_haiku.sh

# 比較ページのみ手動生成（両記事が揃っている場合）
python3 ~/projects/ai_news/scripts/generate_compare.py \
  --week-file 0525 --week-label "5/25〜5/31" --year 2026

# launchd 手動起動
launchctl start com.user.ai_news        # Ollama 版
launchctl start com.user.ai_news_haiku  # Haiku 版

# ログ確認
tail -f ~/projects/ai_news/ai_news.log        # Ollama ログ
tail -f ~/projects/ai_news/ai_news_haiku.log  # Haiku ログ
```

---

## 収集対象トピック

| カテゴリ | 内容 | 最新トピック |
|---|---|---|
| 🤖 モデルリリース | OpenAI / Anthropic / Google / Meta / Mistral 等の新モデル情報 | [GPT-5.4（OpenAI）](https://llm-stats.com/llm-updates) |
| 📄 注目論文 | arXiv等で話題になった研究（LLM・画像生成・エージェント等） | MoEアーキテクチャの実用化加速 |
| 🏢 ビジネス動向 | AI関連企業の動向・資金調達・提携・製品リリース | [Anthropic vs 国防総省（DOD）](https://techcrunch.com/2026/03/09/openai-and-google-employees-rush-to-anthropics-defense-in-dod-lawsuit/) |
| 📜 規制・政策 | 各国のAI規制・ガイドライン・法整備の動き | [米ホワイトハウス AI立法フレームワーク公開](https://www.whitehouse.gov/articles/2026/03/president-donald-j-trump-unveils-national-ai-legislative-framework/) |
| 🛠️ ツール・OSS | 注目のAIツール・ライブラリ・OSSのリリース | [freee-mcp（freee）](https://corp.freee.co.jp/news/20260302freee_mcp.html) |
| 🇯🇵 国内動向 | 日本のAI関連ニュース・省庁・企業の取り組み | [楽天「Rakuten AI 3.0」正式公開](https://www.itmedia.co.jp/aiplus/articles/2603/17/news085.html) |

---

## 最新レポート全文

<!-- 最新の週次まとめ記事をここに表示 -->

# 生成AI週次ダイジェスト（5/30〜6/6）

> 自動生成: 2026-06-06 | 対象期間: 2026-05-30 〜 2026-06-06

## 今週のハイライト

1. **Anthropic: Claude Opus 4.8** — Super-Agentベンチマークでのトップ性能、Legal Agent Benchmark最高スコア、Online-Mind2Web 84%など大幅強化。Fast Modeはコスト3分の1で2.5倍速。
2. **Google DeepMind: Gemini 3.5 Flash + Gemini Omni** — エージェント特化モデル（Terminal-Bench 76.2%、MCP Atlas 83.6%）と動画生成マルチモーダルモデルの2本立て発表。
3. **OpenAI: ChatGPT Dreaming V3** — メモリ機能を刷新。計算コスト5分の1で無料ユーザーへも展開。
4. **デジタル庁: 源内OSSとして公開** — 全府省庁18万人を対象に大規模実証を開始。国産LLM7モデルを試用。

[→ Ollama版 全文を読む](./articles/weekly/2026-0606.md) | [→ Haiku版 全文を読む](./articles/haiku_weekly/2026-0606.md) | [→ Sonnet評価付き比較](./articles/compare/2026-0606.md)
