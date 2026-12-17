# あなたの AIGC ワークステーション

[简体中文](README.md) · [日本語](README.ja.md) · [English](README.en.md) · [한국어](README.ko.md)

![DASHEN LAB / AIGC Workstation](assets/workstation.svg)

まず納品物を決め、次に機材を選ぶ。再実行できる手順、実機サンプル、検証の限界をまとめました。

| 作りたいもの | 入口 |
| --- | --- |
| モデルと予算から機材を選ぶ | [実測データベース・比較手順・選定シート（中国語）](docs/INFERENCE-SELECTOR.md) |
| 画像 → 短い動画 | [キービジュアル、短い映像、再実行できるワークフロー](docs/WORKFLOWS.md) |
| 音声 → アバター → 字幕 | [WAV、完成動画、再読み込みできる SRT](docs/WORKFLOWS.md) |
| 写真 → 編集可能な 3D | [再編集できる Blender ファイル、GLB、寸法確認](docs/WORKFLOWS.md) |
| インタビュー・スキャン・動画 | [一次資料付きの公開事例3件](docs/CASEBOOK.md) |
| 170HX 40G の実機サンプル | [所有者の報告。実使用容量と連続負荷は未確認](docs/170HX-40G.md) |
| [ワークステーションのブックマーク](docs/BOOKMARKS.md) | 保存したプロジェクトと検証記録 |

**ハードウェアの選び方:** [Ryzen AI MAX+ 395 ↔ DGX Spark](docs/max395-vs-dgx-spark.md)

[初版を読む](https://github.com/cat9999aaa/awesome-niche-compute/blob/78c8c038221e8ae6014a58a07ef0aec94457125f/README.ja.md)

## 2026–2027年版 ニッチ計算資源マップ

![Awesome Niche Compute: 2026–2027](assets/cover.svg)

CMP 170HX、Ryzen AI MAX+ 395、DGX Spark、Optane、Intel Arc、エッジ端末の実践ガイド。用途、参加方法、証拠の範囲を記載。2026-12-15確認。掲載は購入推奨、本番認定、商用許諾を意味しません。

## 🧰 ハードウェアとコミュニティ

- **[Club CMP 170HX](https://github.com/PixelML/club-170hx)** — 170HXの単・複数GPU実測。再現報告には基板モデルと匿名化したログを添えてIssueへ。
- **[CMP 170HX Technical Wiki](https://github.com/Consensus-Protocol/cmp170hx)** — HBM、PCIe、ファームウェアの技術Wiki。別の基板リビジョンに結果を外挿しない。
- **[amperegen · sunjeewa](https://github.com/sunjeewa/amperegen)** — CUDA特化の推論。リリース、量子化、コンテキスト、投機デコードの設定を確認。
- **[Framework Strix Halo Community](https://community.frame.work/t/amd-strix-halo-ryzen-ai-max-395-gpu-llm-performance-tests/72521)** — Strix Haloの実測スレッド。登録後、機種、カーネル、バックエンドを明記して投稿。
- **[AMD ROCm Compatibility Matrix](https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html)** — 公式互換表。gfx1151、OS、用途を確認。個別モデルの実測とは別。
- **[DGX Spark / GB10 Forum · @NVIDIAAIDev](https://forums.developer.nvidia.com/c/accelerated-computing/dgx-spark-gb10)** — 公式フォーラム。NVIDIA Developerでログインし、DGX OS、イメージタグ、構成を添える。
- **[DGX Spark Playbooks](https://build.nvidia.com/spark)** — 公式の導入・2ノード手順。まず単体の基準値を取る。
- **[Spark Arena · @spark_arena](https://huggingface.co/sparkarena)** — GB10のコミュニティ実測。sparkrun READMEの案内から参加、またはレシピを投稿。
- **[spark-vllm-docker · eugr](https://github.com/eugr/spark-vllm-docker)** — Spark単体・クラスタ向けvLLMコンテナ。README、タグ、Issueを参照。
- **[ServeTheHome](https://forums.servethehome.com/)** — 企業向けSSD、Optane、サーバー、NIC。登録後、該当分野へ投稿。
- **[Proxmox Support Forum](https://forum.proxmox.com/)** — 中古ワークステーションの仮想化とパススルー。ホスト版と構成を添えて質問。
- **[Intel Optane / Intel Arc](https://www.intel.com/content/www/us/en/support/articles/000028273/technologies/memory-and-storage.html)** — IntelのSSD・永続メモリー資料。Arcはllama.cppのSYCL文書で別に確認。

## ⚙️ ローカル推論とエッジ

- **[Lemonade](https://github.com/lemonade-sdk/lemonade)** — ローカルモデル配信。OS別バックエンドを確認し、READMEからDiscord・Issueへ。
- **[FastFlowLM](https://github.com/ROCm/FastFlowLM)** — AMD NPUランタイム。対応モデルと測定範囲を確認。DiscordはREADMEから。
- **[Strix Halo Toolboxes · kyuz0](https://github.com/kyuz0/amd-strix-halo-toolboxes)** — Linux ROCm/Vulkanコンテナ。タグを固定し、版固有の問題はIssueへ。
- **[Gufo](https://github.com/gufo-org/gufo)** — ROCm、長文脈、複数ノードの実験PR。実験ブランチは本番保証外。
- **[Strata](https://github.com/Niko1221/Strata)** — OS・エンジン版・モデル対応を確認。Windows HIPとNPUは別。
- **[llama.cpp / SYCL](https://github.com/ggml-org/llama.cpp/blob/master/docs/backend/SYCL.md)** — Arc、GGUF、端末推論の比較基準。上流Discussionsで設定を比較。
- **[vLLM · @vllm_project](https://github.com/vllm-project/vllm)** — 配信と負荷試験。対応を確認後、テールレイテンシを測る。フォーラムとSlackはREADME。
- **[Qwen 4 · @Alibaba_Qwen](https://github.com/QwenLM/Qwen4)** — モデルカード、量子化、導入資料。活性パラメータ数と重み容量は別。
- **[qwen4-phone](https://github.com/off-grid-ai/qwen4-phone)** — 専門家キャッシュを使うAndroid CPU実験。Pixel TPUの結果ではない。
- **[Google Tensor SDK](https://developers.google.com/edge/tensor-sdk/lgt-skill)** — Pixel TPUのコンパイルと計測。対照モデル、サブグラフ、全モデルを分ける。

## 🎬 映像・音声・3D

- **[ComfyUI · @ComfyUI](https://github.com/Comfy-Org/ComfyUI)** — 画像・動画ワークフロー。ノード版、モデルライセンス、総出力時間を記録。
- **[Qwen3-ASR · @Alibaba_Qwen](https://github.com/QwenLM/Qwen3-ASR)** — 中国語ASRとアラインメント。実音声で校正時間と字幕読み込みを確認。
- **[Qwen-SVG · @Alibaba_Qwen](https://github.com/QwenLM/Qwen-SVG)** — 編集可能なSVGとアニメーション。コードのレンダリングと画素拡散を区別。
- **[Blender glTF I/O](https://github.com/KhronosGroup/glTF-Blender-IO)** — 3D納品の入口。閲覧はGLB、編集可能な形状と寸法根拠はソースで。

## 🏭 企業導入とガバナンス

- **[MCP Specification](https://modelcontextprotocol.io/specification)** — ツール・リソースの接続仕様。最小権限、監査、承認から。
- **[A2A Specification](https://a2a-protocol.org/latest/specification/)** — エージェント発見と引き継ぎ。Agent Cardは認可・決済証明ではない。
- **[LiteLLM Gateway](https://docs.litellm.ai/docs/proxy/virtual_keys)** — ゲートウェイ、案件別キー・予算。課金集計と障害時動作は試験する。
- **[OpenTelemetry GenAI](https://opentelemetry.io/docs/specs/semconv/gen-ai/)** — モデル、遅延、失敗を追跡。追跡IDを残し、生の顧客プロンプトは既定で収集しない。

## 🧪 検収できる作業を一つ選ぶ
- 旧型GPU：同じモデルで1枚と2枚を比較し、搭載可否、初回トークン、単一要求の速度、同時実行時のテールレイテンシを記録。
- 統合メモリ：OSと実行基盤を固定し、同じスクリプトでCPU・GPU・NPUを比較。ログがなければNPU実行とは判定しない。
- 企業導入：業務と責任者を一つに絞り、人手で正解を付けたデータでブラインド比較。読み取り専用で試し、予算超過・権限外・根拠不足は人に戻す。採用結果1件のコスト、手直し、切り戻しを測る。

## 🔓 オープンな重みとクローズドなサービス
170HXの技術記録やSparkの公開レシピは、失敗を次の技術者が調べられる形にします。Anthropicの共同創業者でCEOのDario Amodeiは、先端AIのリスクを論じ、規制や一定の半導体輸出管理を支持しています。リスクの検証は必要です。一方、少数の事業者のホスト型APIを産業全体の安全境界にすることには反対です。誰が独立監査を行い、取引先なしでどう復旧するのかを問うべきです。

OpenAIはApache 2.0のgpt-oss重みを公開しています。ただし、重みの公開は学習データや手順の完全公開とは異なります。ホスト型の製品には、バージョン固定、ログのエクスポート、他社またはオフラインへの移行試験を求めます。両社とも契約で回答できる論点です。

## 🤝 この地図を一緒に育てる
役に立ったらStarや共有を。一次資料、確認できる作者、機材、版、測定条件と失敗例を添えてIssueまたはPRを送ってください。認証情報、顧客資料、出典の違う性能値は掲載しません。

- [Dario Amodei — The Adolescence of Technology](https://darioamodei.com/essay/the-adolescence-of-technology) · [Anthropic leadership](https://investor.anthropic.com/leadership-governance/co-founders-executives/default.aspx)
- [OpenAI — Introducing gpt-oss](https://openai.com/index/introducing-gpt-oss/)

[Contributing](CONTRIBUTING.md) · [Source and account verification](docs/SOURCES.md)
