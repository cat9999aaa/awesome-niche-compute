# 工作站收藏夹 / Workstation Bookmarks

从「每日杂货」中的技术收藏、MAX 395 实测总索引和 12 月 15–17 日的日报整理。这里链接到公开原始项目和记录，不复制私人网盘文件。**官方文档**说明已描述的能力；**社区项目/记录**不是本仓库实测；**开发实验**不代表当前发布版本可用。核对日期：2026-12-17。

## 01 · AIGC / 创作与交付

| 项目 | 收藏价值和使用边界 |
| --- | --- |
| [Strix Halo ComfyUI Toolboxes](https://github.com/kyuz0/amd-strix-halo-comfyui-toolboxes) | 社区项目。按镜像及 ROCm 版本组织 Linux 上的 AMD ComfyUI 环境。先跑可导出的单图，再加节点和模型；不要把一个镜像的成绩当作 Windows 成绩。 |
| [HaloDiffuse](https://github.com/Legendofzaday/halodiffuse) | 社区项目。观察 Strix Halo 专用扩散路线，优先拿同一工作流和通用引擎做 A/B。 |
| [TRELLIS.2 · gfx1151 ROCm](https://github.com/ron-ytsma/trellis2-rocm-gfx1151) | 社区适配。单图到 3D，再用可重开的工程、尺度和独立材质做验收；生成网格不等于可施工模型。 |
| [SoulX-FlashHead-ROCm](https://github.com/atfa/SoulX-FlashHead-ROCm) | 社区适配。把数字人的首帧延迟、持续帧率和声画同步分开测；使用授权的肖像和声音。 |
| [H3 HIP 性能日志](https://github.com/alexhegit/h3-hip.c/blob/main/docs/PERFORMANCE.md) | 社区记录。看加速的是 VAE、单个阶段还是整次导出；不把某个实现或权重的表现当作所有 MiniMax 服务的本地可用证明。 |
| [LingBot World v2 ROCm](https://github.com/boxwrench/lingbot-world-v2-rocm) | 社区实验。交互式世界模型值得看“首次可见画面”和“下一个动作何时可用”，不要把样例当成稳定实时帧率。 |

## 02 · 语音、视觉和端侧

| 项目 | 收藏价值和使用边界 |
| --- | --- |
| [faster-whisper / Strix Halo](https://github.com/nabe2030/faster-whisper-rocm-strix-halo) | 社区项目。转写测试应同时记录音频时长、语言、词级时间码和人工校对时间。 |
| [Navi TTS](https://github.com/shawnshekari/navi-tts) | 社区项目。作为语音合成路线备选；区别首段出声、全文导出与音色授权。 |

## 03 · 推理、缓存和异构

| 项目 | 收藏价值和使用边界 |
| --- | --- |
| [Basalt 0.7.3](https://github.com/jesdga95/basalt/blob/main/docs/changelog/0.7.3.md) | 「每日杂货」视频线索回查到了官方变更日志。作者说明 STQ 有 12/16 GB 路线；能启动、单用户速度与 16 路聚合吞吐必须分别看。没有把视频标题中的速度移植到 3060 或 170HX。 |
| [Atomic Chat](https://github.com/AtomicBot-ai/Atomic-Chat) | 「每日杂货」X 收藏补到项目主页。本地模型图形界面和服务入口；核对每项能力使用的实际后端，不由产品总表推断每台设备都支持。 |
| [AMD Strix Halo 调优文档](https://rocm.docs.amd.com/en/docs-7.2.0/how-to/system-optimization/strixhalo.html) | 官方文档。调驱动和内存之前先对照指定版本，记录固件、操作系统和后端。 |

## 04 · 内容工具 / 补充收藏

- [Lieflat Less AI Tone](https://github.com/larashero3-dotcom/lieflat-less-ai-tone/blob/main/README.en.md)：由「每日杂货」视频线索找到作者仓库。放在成稿润色一栏，不当作模型性能工具；不采信转发中的 Star 数和“检测 AI 准确率”说法。

## 已收录项目 · 本次补充的证据

Gufo 和 FastFlowLM 的主条目在[硬件与社区目录](../README.md)。这里只挂本次新增的实测记录和 PR，不另计项目。

- **Gufo**
  - [Gufo #2081：局部蒙版重绘](https://github.com/gufo-org/gufo/pull/2081)：开发实验。适合追踪“只改局部”的方案；作者的热降频使速度对比不宜外推。
  - [Gufo #2080：Loom 共享前缀](https://github.com/gufo-org/gufo/pull/2080)：上游开发记录。比较多会话复用系统提示时的等待，不把命中缓存后的时间写成生成速度。
  - [Gufo #2085：长推理实验](https://github.com/gufo-org/gufo/pull/2085)：开发实验。注意测试是否达到输出上限、能否完成原任务；吞吐上升不代表答案质量不变。
- **FastFlowLM**
  - [FastFlowLM #1407：MiniCPM 视觉](https://github.com/ROCm/FastFlowLM/pull/1407)：上游开发记录。下载大小、进程内存和整机峰值不是一回事；单槽与多槽不要横比。
  - [FastFlowLM 视觉基准](https://fastflowlm.com/docs/benchmarks/d3_results/)：项目方基准。用作轻量图像理解的模型与设备对照；不拿它替代自己的任务集。
  - [FastFlowLM #1470：NPU 预填充](https://github.com/ROCm/FastFlowLM/pull/1470)：开发实验。在特定热态、2K 输入下比较预填充；不外推到 GPU 解码、长上下文或完整生成。
  - [FastFlowLM #1438：混合 MoE](https://github.com/ROCm/FastFlowLM/pull/1438)：开发实验。归为 CPU/GPU/NPU 协作的研究线索；不把 CPU 模拟接口或编译通过写成真机混合推理。

短链接或 X 帖无法对应到原作者、模型卡或有细节的公开记录时，先留作候选，不填跑分和适配结论。

## 从旧日报补出的第二批

继续从 MAX 395 实测目录和冷门算力日报的存档回溯。这一批按维护项目去重；同一上游的不同变体放到下面的相关实验，不另建主条目。

### 创作与后期

- [ComfyUI-ROCm-Docker](https://github.com/gexqin/ComfyUI-ROCm-Docker)：AMD ROCm 的 ComfyUI 容器，可和原收藏的 Toolbox 比较；比对驱动与镜像版本。
- [rocm-ninodes](https://github.com/iGavroche/rocm-ninodes)：AMD 上的 ComfyUI 节点优化。用同图同种子比较输出和耗时，不把单节点提升当作整链提速。
- [amd-ai-linux-genai-platform](https://github.com/Octanium91/amd-ai-linux-genai-platform)：Linux 上不用 ROCm 的 Vulkan 生图、视频服务，可对照 Radeon 上的队列和模型管理。
- [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN)：图像放大与恢复；交付前检查文字和纹理有没有被错误补出。
- [PySceneDetect](https://github.com/Breakthrough/PySceneDetect)：按切镜拆分视频，适合给短剧流程做素材编目；闪光和快速运动误切需抽查。
- [RealtimeDepth](https://github.com/kotetsuy/RealtimeDepth)：实时深度路线，和下方多照片重建是不同任务；深度结果不等同测量。
- [3dslam3](https://github.com/kotetsuy/3dslam3)：多张照片生成 Gaussian Splat，并提供本地查看；不能替代可编辑的建模工程。

### 语音、数字人和机器人

- [npuhalo-speech](https://github.com/julianmb/npuhalo-speech)：Strix Halo 的 XDNA2 语音转写及分人整合。检查分人和转写各跑在哪类设备，别笼统写成全链 NPU。
- [ha-voice-rocm](https://github.com/ndom91/ha-voice-rocm)：用 Wyoming 接入 Home Assistant 的本地语音实验；看监听到回复的完整时延。
- [echo-tts](https://github.com/jordandare/echo-tts)：Echo-TTS 的上游推理实现；先核对授权，再测声音一致性和首段延迟。
- [fish-audio-strix-halo](https://github.com/Zetaphor/fish-audio-strix-halo)：Fish Audio S2-Pro 的 Strix Halo ROCm 自托管路线；不等同本仓实测或商业授权。
- [reachy-mini-sts-pipeline](https://github.com/kamjin3086/reachy-mini-sts-pipeline)：Reachy Mini Lite 本地 STT→LLM→TTS 串联，带安装和性能记录，适合端到端语音复现。
- [Qwen3-TTS-Openai-Fastapi](https://github.com/glarione/Qwen3-TTS-Openai-Fastapi)：把 Qwen3-TTS 包成应用接口；验证分段流式、端到端等待和失败回退。

### 本地推理与系统工具

- [strix.cpp](https://github.com/ArtomYuan/strix.cpp)：llama.cpp 衍生的 Strix Halo 专向多模态实现；用它测优化，不和原项目重复算同一套配置。
- [crucible-strix-halo](https://github.com/jaedync/crucible-strix-halo)：gfx1151 HIP/EXL3 推理及分层 KV 缓存；以模型、量化、上下文和并发为单位做对照。
- [hal0](https://github.com/Hal0ai/hal0)：Strix Halo 自托管推理编排和本地 API；测路由和隔离，不把管理面当作推理加速器。
- [xdna-top](https://github.com/boxwrench/xdna-top)：看 XDNA NPU 与 iGPU 活动的监控候选；设备活跃不代表同一模型实现混合执行。
- [Strix-Halo-Linux-NPU-Concurrency](https://github.com/LucRoot/Strix-Halo-Linux-NPU-Concurrency)：CPU/GPU/NPU 分工实验。作者报告了路由准确性失败样本；按非商用许可看待，不当作已有混合单模型部署。
- [rocm-cli](https://github.com/ROCm/rocm-cli)：AMD GPU 环境、服务和遥测的命令行入口；记录具体 ROCm 版本。
- [RyzenAI-SW](https://github.com/amd/RyzenAI-SW)：AMD Ryzen AI 软件栈的官方代码与文档入口；模型和操作系统按版本矩阵核对。
- [librocdxg](https://github.com/ROCm/librocdxg)：ROCm 在 WSL 方向的上游接口；不等同每款 Strix Halo 驱动都支持。
- [hello-rocm](https://github.com/datawhalechina/hello-rocm)：ROCm 社区实作教程；用来找起步样例，不替代最新官方兼容矩阵。

### 冷门后端和社区基准

- [vllm-gaudi](https://github.com/vllm-project/vllm-gaudi)：vLLM 针对 Intel Gaudi 的硬件插件，区别于 Intel Arc。
- [vllm-ascend](https://github.com/vllm-project/vllm-ascend)：vLLM 昇腾插件；按型号、CANN 版本和模型支持矩阵选。
- [ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp)：独立维护的 llama.cpp 衍生分支，偏量化与推理实验；不混用上游基准。
- [strix-halo-ai-benchmarks](https://github.com/rolandpascua-cloud/strix-halo-ai-benchmarks)：社区 Lemonade 与 vLLM 对照；检查相同模型、上下文和内存配置才比较。
- [strix-halo-llm-speeds](https://github.com/huppiflupp/strix-halo-llm-speeds)：作者同机汇总的生成与提示词处理速度，两种指标不要混用。
- [strix-halo-llm-tests](https://github.com/sergeant82d/strix-halo-llm-tests)：Strix Halo 多引擎和任务测试，带原始结果；用来做复跑基线，不算本仓实测。

### 归在原条目下，不重复计数

- **H3 HIP**：补同一模型的 [H3-HRX](https://github.com/zacharydenton/h3-hrx) 和 [DanCard 的 ROCm/ComfyUI 实验](https://github.com/DanCard/minimax-h3-strix-halo) 作为对照。后端及测试范围不同，不能把两份成绩并为单一速度。
- **Gufo**：补 [Windows 双机任务池](https://github.com/D3rPapst/gufo-studio-windows) 和 [DeepSeek V4.1 扩展](https://github.com/franzmoca/ds41-gufo-extension) 作为衍生实验。任务池不表示两台机内存对一个模型透明合并。
- **TRELLIS.2**：补 [Strix Halo 文本到带纹理 GLB 的流程](https://github.com/hec-ovi/text-to-3D-skill)，不再新建第二个 TRELLIS.2 条目。
- **Strix Halo Toolboxes**：补同一维护者的 [图像与视频镜像](https://github.com/kyuz0/amd-strix-halo-image-video-toolboxes)。
- **Qwen3-TTS ROCm**：补 [专用性能调优](https://github.com/shaoyoushi/Qwen3TTS-ROCm-Optimization)，不跟接口封装重复算成新模型。

[← 工作站首页](../README.md) · [工作流](WORKFLOWS.md) · [公开案例](CASEBOOK.md) · [170HX 40G 样卡](170HX-40G.md)
