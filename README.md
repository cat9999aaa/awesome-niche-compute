# 你的 AIGC 工作站

[简体中文](README.md) · [日本語](README.ja.md) · [English](README.en.md) · [한국어](README.ko.md)

![DASHEN LAB / AIGC Workstation](assets/workstation.svg)

先选要交付的东西，再选机器。这里收录可复现的路线、硬件样卡和失败条件。

| 交付任务 | 从哪里开始 |
| --- | --- |
| 按模型和预算选机器 | [实测数据库、筛选步骤和客户选型单](docs/INFERENCE-SELECTOR.md) |
| 生图 → 短视频 | [主视觉 PNG、短镜头和可重跑的工作流](docs/WORKFLOWS.md) |
| 配音 → 数字人 → 字幕 | [WAV、成片和能导回剪辑软件的 SRT](docs/WORKFLOWS.md) |
| 照片 → 可编辑 3D | [能重开的 Blender 工程、GLB 及尺寸核对](docs/WORKFLOWS.md) |
| 访谈、扫描件与视频 | [三条带一手出处的公开案例](docs/CASEBOOK.md) |
| 170HX 40G 样卡 | [持有人报告；显存实用与连续负载另验](docs/170HX-40G.md) |
| [收藏夹](docs/BOOKMARKS.md) | 来自每日杂货、MAX 395 总索引和近期日报 |

**硬件路线:** [Ryzen AI MAX+ 395 ↔ DGX Spark](docs/max395-vs-dgx-spark.md)

[历史版本](https://github.com/cat9999aaa/awesome-niche-compute/blob/78c8c038221e8ae6014a58a07ef0aec94457125f/README.md)

## 2026~2027 可以收藏的冷门算力地图！

![Awesome Niche Compute: 2026–2027](assets/cover.svg)

围绕 170HX、Ryzen AI MAX+ 395、DGX Spark、傲腾、Intel Arc 和边缘设备的工程目录。每个入口都给出用途、参与方式或证据边界。更新核对：2026-12-15。收录不代表推荐购买、生产认证或具备商业授权。

## 🧰 硬件与社区

- **[Club CMP 170HX](https://github.com/PixelML/club-170hx)** — 社区实测；看 170HX 单卡、多卡及模型配方，复现后带板卡型号与脱敏日志提 Issue。
- **[CMP 170HX Technical Wiki](https://github.com/Consensus-Protocol/cmp170hx)** — 社区逆向资料；核对 HBM、PCIe、固件及未解问题，不跨批次外推。
- **[amperegen · sunjeewa](https://github.com/sunjeewa/amperegen)** — CUDA 专项推理；看 Releases、模型和量化支持，报告上下文与预测解码。
- **[Framework Strix Halo Community](https://community.frame.work/t/amd-strix-halo-ryzen-ai-max-395-gpu-llm-performance-tests/72521)** — Strix Halo 社区实测。注册论坛回帖时写明机器、内核和后端。
- **[AMD ROCm Compatibility Matrix](https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html)** — 按 gfx1151、操作系统和工作负载查官方矩阵；不等于具体模型已实测。
- **[DGX Spark / GB10 Forum · @NVIDIAAIDev](https://forums.developer.nvidia.com/c/accelerated-computing/dgx-spark-gb10)** — 官方论坛。注册 NVIDIA Developer 账号，带 DGX OS、镜像标签、单/多机拓扑发帖。
- **[DGX Spark Playbooks](https://build.nvidia.com/spark)** — 官方部署与双机教程；先在单机跑通，再测双机实际收益。
- **[Spark Arena · @spark_arena](https://huggingface.co/sparkarena)** — GB10 社区榜和配方；到 sparkrun README 找 Discord 或通过配方库提交。
- **[spark-vllm-docker · eugr](https://github.com/eugr/spark-vllm-docker)** — Spark 单机和多节点 vLLM 镜像；看 README、版本标签、Issues。
- **[ServeTheHome](https://forums.servethehome.com/)** — 企业 SSD、傲腾、退役服务器和网卡；按部件在对应板块注册发帖。
- **[Proxmox Support Forum](https://forum.proxmox.com/)** — 旧工作站虚拟化和直通；带设备拓扑与宿主机版本去提问。
- **[Intel Optane / Intel Arc](https://www.intel.com/content/www/us/en/support/articles/000028273/technologies/memory-and-storage.html)** — 官方区分 SSD 与持久内存产品；Arc 看 llama.cpp 的 SYCL 文档，不与 Optane 混作一条加速路径。

## ⚙️ 本地推理与端侧

- **[Lemonade](https://github.com/lemonade-sdk/lemonade)** — 本地模型服务；核对 Windows/Linux 后端，用 README 的 Discord 或 Issues 交流。
- **[FastFlowLM](https://github.com/ROCm/FastFlowLM)** — AMD NPU 路线。按官方模型表与测量边界看；Discord 在 README。
- **[Strix Halo Toolboxes · kyuz0](https://github.com/kyuz0/amd-strix-halo-toolboxes)** — Linux ROCm/Vulkan 容器，按镜像标签复现；到仓库 Issues 报版本差异。
- **[Gufo](https://github.com/gufo-org/gufo)** — 跟踪 ROCm、长上下文和实验多节点 PR；实验分支不能当稳定部署。
- **[Strata](https://github.com/Niko1221/Strata)** — 查目标平台、引擎版本与模型兼容；Windows HIP 不自动等于 NPU。
- **[llama.cpp / SYCL](https://github.com/ggml-org/llama.cpp/blob/master/docs/backend/SYCL.md)** — Arc、GGUF 和边缘 CPU 的对照入口，设置和实测请到上游 Discussions。
- **[vLLM · @vllm_project](https://github.com/vllm-project/vllm)** — 企业服务与并发压测。先查模型和平台，再测尾延迟；论坛与 Slack 在 README。
- **[Qwen 4 · @Alibaba_Qwen](https://github.com/QwenLM/Qwen4)** — 模型卡、量化、部署和链接入口。35B-A3B 的活跃参数不等于权重容量。
- **[qwen4-phone](https://github.com/off-grid-ai/qwen4-phone)** — 安卓 CPU 社区实验；看基线、专家缓存与输出，不能写成 Pixel TPU 已通过。
- **[Google Tensor SDK](https://developers.google.com/edge/tensor-sdk/lgt-skill)** — Pixel TPU 编译与基准入口；G5 对照模型、定制子图和完整模型分开。

## 🎬 影像、语音与 3D

- **[ComfyUI · @ComfyUI](https://github.com/Comfy-Org/ComfyUI)** — 生图与视频工作流；提交工作流、节点版本、模型许可与完整导出时间。
- **[Qwen3-ASR · @Alibaba_Qwen](https://github.com/QwenLM/Qwen3-ASR)** — 中文转写、语种识别、时间对齐。用真实录音做校对耗时与字幕导入验收。
- **[Qwen-SVG · @Alibaba_Qwen](https://github.com/QwenLM/Qwen-SVG)** — 可执行矢量与动画源码。“生成代码后渲染”和逐像素视频扩散分开。
- **[Blender glTF I/O](https://github.com/KhronosGroup/glTF-Blender-IO)** — 三维交付接口，GLB 供浏览，源工程保留可编辑几何和尺寸依据。

## 🏭 企业转型与治理

- **[MCP Specification](https://modelcontextprotocol.io/specification)** — 模型调用工具和访问资源的接口；先上授权、审计和审批。
- **[A2A Specification](https://a2a-protocol.org/latest/specification/)** — Agent 间能力发现和任务交接；Agent Card 不等于权限或收费凭证。
- **[LiteLLM Gateway](https://docs.litellm.ai/docs/proxy/virtual_keys)** — 统一入口与按项目密钥、额度；预算计数和故障回退仍要验证。
- **[OpenTelemetry GenAI](https://opentelemetry.io/docs/specs/semconv/gen-ai/)** — 跟踪模型、延迟和故障；保留追踪 ID，不默认收集客户原始提示。

## 🧪 先选一个能验收的任务
- 旧卡：同一模型单卡与双卡，分别比能否装下、首字时间、单路速度和并发尾延迟。
- 统一内存：锁定系统、驱动与后端，按同一脚本比较 CPU、GPU 或 NPU；没有后端日志就不认定用了 NPU。
- 企业：挑一个流程、一个负责人和一批已经人工判定的样本。先并行盲测，再上只读试点；超预算、越权或缺证就交回人。最后按通过件成本、返工和回滚验收。

## 🔓 开放模型与闭源服务
170HX 的社区文档和 Spark 的公开配方，让不同机器上的失败也能成为别人可接手的工单。Dario Amodei 以 Anthropic 联合创始人及 CEO 的身份公开讨论高能力模型的风险，并为一定范围的监管和芯片出口管制辩护。风险值得认真看；我反对把少数厂商的托管接口当成整个行业的安全边界。采购还应该追问：谁能独立审计？客户能否脱离供应商恢复？

OpenAI 提供了 Apache 2.0 的 gpt-oss 开放权重，这点值得承认。开放权重也不等于公布训练数据或全部训练流程。对只作为托管服务交付的系统，我在意版本能否固定、日志能否导出、别家或离线能否接管。两家都可以被要求把这些问题写进合同。

## 🤝 帮这张地图多一条可走的路
觉得有用就点 Star、转给正在选机器的人；欢迎提 Issue 或 PR。附上项目原始入口、可核验作者、适用硬件、版本、测试条件和失败记录。别贴凭证、客户资料，不把宣传数字写成本人实测。

- [Dario Amodei — The Adolescence of Technology](https://darioamodei.com/essay/the-adolescence-of-technology) · [Anthropic leadership](https://investor.anthropic.com/leadership-governance/co-founders-executives/default.aspx)
- [OpenAI — Introducing gpt-oss](https://openai.com/index/introducing-gpt-oss/)

[Contributing](CONTRIBUTING.md) · [Source and account verification](docs/SOURCES.md)
