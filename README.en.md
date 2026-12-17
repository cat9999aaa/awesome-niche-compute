# Your AIGC Workstation

[简体中文](README.md) · [日本語](README.ja.md) · [English](README.en.md) · [한국어](README.ko.md)

![DASHEN LAB / AIGC Workstation](assets/workstation.svg)

Start with what you need to deliver, then pick a machine. Find repeatable workflows, sample hardware and known limits.

| Deliverable | Where to start |
| --- | --- |
| Choose hardware by model and budget | [Measured recipes, comparison steps and buyer worksheet](docs/INFERENCE-SELECTOR.md) |
| Image → short video | [Key visual, short shot and runnable workflow](docs/WORKFLOWS.md) |
| Voice → avatar → captions | [WAV, video and an SRT you can re-import](docs/WORKFLOWS.md) |
| Photo → editable 3D | [Reopenable Blender project, GLB and a dimensional check](docs/WORKFLOWS.md) |
| Interviews, scans and video | [Three public cases with first-party evidence](docs/CASEBOOK.md) |
| 170HX 40G sample | [Owner-reported; usable memory and sustained load not yet verified](docs/170HX-40G.md) |
| [Workstation bookmarks](docs/BOOKMARKS.md) | Curated projects and experiment notes |

**Hardware routes:** [Ryzen AI MAX+ 395 ↔ DGX Spark](docs/max395-vs-dgx-spark.md)

[Original edition](https://github.com/cat9999aaa/awesome-niche-compute/blob/78c8c038221e8ae6014a58a07ef0aec94457125f/README.en.md)

## 2026–2027 Field Guide to Niche Compute

![Awesome Niche Compute: 2026–2027](assets/cover.svg)

A field guide to the CMP 170HX, Ryzen AI MAX+ 395, DGX Spark, Optane, Intel Arc and edge devices. Entries explain their purpose, participation or evidence limits. Checked on 2026-12-15. Inclusion is not a purchase recommendation, production certification or commercial license.

## 🧰 Hardware & communities

- **[Club CMP 170HX](https://github.com/PixelML/club-170hx)** — 170HX community recipes and single/multi-GPU results; include board model and redacted logs in issues.
- **[CMP 170HX Technical Wiki](https://github.com/Consensus-Protocol/cmp170hx)** — Community reference for HBM, PCIe and firmware; avoid extrapolating between board revisions.
- **[amperegen · sunjeewa](https://github.com/sunjeewa/amperegen)** — Specialized CUDA inference; check releases, quantization, context and speculative settings.
- **[Framework Strix Halo Community](https://community.frame.work/t/amd-strix-halo-ryzen-ai-max-395-gpu-llm-performance-tests/72521)** — Strix Halo field reports; join the forum and list the system, kernel and backend.
- **[AMD ROCm Compatibility Matrix](https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html)** — Official matrix: check gfx1151, OS and workload; it does not validate a specific model.
- **[DGX Spark / GB10 Forum · @NVIDIAAIDev](https://forums.developer.nvidia.com/c/accelerated-computing/dgx-spark-gb10)** — Official forum. Sign in with NVIDIA Developer and include DGX OS, image tag and topology.
- **[DGX Spark Playbooks](https://build.nvidia.com/spark)** — Official deployment and dual-node guides; establish a single-node baseline first.
- **[Spark Arena · @spark_arena](https://huggingface.co/sparkarena)** — Community GB10 benchmarks; join via the sparkrun README or contribute recipes.
- **[spark-vllm-docker · eugr](https://github.com/eugr/spark-vllm-docker)** — vLLM containers for Spark nodes and clusters; start with README, tags and issues.
- **[ServeTheHome](https://forums.servethehome.com/)** — Enterprise SSDs, Optane, servers and NICs; register and post in the matching subforum.
- **[Proxmox Support Forum](https://forum.proxmox.com/)** — Virtualization and passthrough for used workstations; include host version and topology.
- **[Intel Optane / Intel Arc](https://www.intel.com/content/www/us/en/support/articles/000028273/technologies/memory-and-storage.html)** — Intel's SSD and persistent-memory product reference; see the llama.cpp SYCL guide for Arc.

## ⚙️ Inference & edge

- **[Lemonade](https://github.com/lemonade-sdk/lemonade)** — Local model serving; check platform backends and join Discord or Issues via README.
- **[FastFlowLM](https://github.com/ROCm/FastFlowLM)** — AMD NPU runtime; inspect its model catalog and benchmark scope; Discord in README.
- **[Strix Halo Toolboxes · kyuz0](https://github.com/kyuz0/amd-strix-halo-toolboxes)** — Linux ROCm/Vulkan containers; pin image tags and file version-specific issues.
- **[Gufo](https://github.com/gufo-org/gufo)** — Follow ROCm, long-context and experimental multi-node PRs; treat branches as experiments.
- **[Strata](https://github.com/Niko1221/Strata)** — Check target platforms and model support; Windows HIP does not imply NPU execution.
- **[llama.cpp / SYCL](https://github.com/ggml-org/llama.cpp/blob/master/docs/backend/SYCL.md)** — Baseline for Arc, GGUF and edge inference; compare settings in upstream discussions.
- **[vLLM · @vllm_project](https://github.com/vllm-project/vllm)** — Production serving and load tests. Check support, then measure tail latency; forum and Slack in README.
- **[Qwen 4 · @Alibaba_Qwen](https://github.com/QwenLM/Qwen4)** — Model cards, quants and deployment. Active parameters are not the full weight footprint.
- **[qwen4-phone](https://github.com/off-grid-ai/qwen4-phone)** — Community Android CPU experiment with expert caching; not a Pixel TPU result.
- **[Google Tensor SDK](https://developers.google.com/edge/tensor-sdk/lgt-skill)** — Pixel TPU compilation and benchmarks; separate controls, custom subgraphs and full models.

## 🎬 Media, speech & 3D

- **[ComfyUI · @ComfyUI](https://github.com/Comfy-Org/ComfyUI)** — Image and video graphs; capture nodes, versions, model licenses and total export time.
- **[Qwen3-ASR · @Alibaba_Qwen](https://github.com/QwenLM/Qwen3-ASR)** — Mandarin ASR and alignment; validate with real audio, review time and subtitle import.
- **[Qwen-SVG · @Alibaba_Qwen](https://github.com/QwenLM/Qwen-SVG)** — Editable SVG source and animation; distinguish code-to-render from pixel diffusion.
- **[Blender glTF I/O](https://github.com/KhronosGroup/glTF-Blender-IO)** — 3D delivery bridge: GLB for viewing, source files for editable geometry and scale evidence.

## 🏭 Enterprise adoption & governance

- **[MCP Specification](https://modelcontextprotocol.io/specification)** — Tools and resources interface; start with least privilege, logging and approvals.
- **[A2A Specification](https://a2a-protocol.org/latest/specification/)** — Agent discovery and handoffs. An Agent Card is not authorization or a payment receipt.
- **[LiteLLM Gateway](https://docs.litellm.ai/docs/proxy/virtual_keys)** — Gateway, project keys and budgets; test accounting and failover rather than assuming them.
- **[OpenTelemetry GenAI](https://opentelemetry.io/docs/specs/semconv/gen-ai/)** — Trace models, latency and failures; keep trace IDs without capturing raw customer prompts by default.

## 🧪 Start with one acceptance test
- Old accelerators: compare one vs. two cards with the same model. Record fit, time to first token, per-request decode and tail latency at concurrency.
- Unified memory: pin OS and backend; compare CPU, GPU or NPU with the same script. No backend trace means no NPU claim.
- Enterprise: choose one workflow, one owner and a human-labeled set. Run a blind comparison and then a read-only pilot. Escalate policy, budget and evidence failures. Judge cost per accepted result, rework and rollback.

## 🔓 Open weights and closed services
Community 170HX notes and Spark recipes turn a failed run into something the next engineer can investigate. Dario Amodei, Anthropic's co-founder and CEO, has publicly discussed frontier risks while arguing for regulation and some chip export controls. Those risks deserve scrutiny. I disagree with making a few providers’ hosted interfaces the boundary of AI safety. Procurement should ask who can independently audit the system and how the customer can recover without that supplier.

OpenAI has released gpt-oss under Apache 2.0. Open weights do not imply release of all training data or methods. For hosted-only systems, I want version pinning, exportable logs, and tested migration to another provider or offline operation. Both companies should be asked to put those answers in the contract.

## 🤝 Help improve the map
Star or share the list if it helps. Open an issue or PR with the primary source, verified attribution, hardware, version, test conditions and failures. No credentials, client records or misattributed performance claims.

- [Dario Amodei — The Adolescence of Technology](https://darioamodei.com/essay/the-adolescence-of-technology) · [Anthropic leadership](https://investor.anthropic.com/leadership-governance/co-founders-executives/default.aspx)
- [OpenAI — Introducing gpt-oss](https://openai.com/index/introducing-gpt-oss/)

[Contributing](CONTRIBUTING.md) · [Source and account verification](docs/SOURCES.md)
