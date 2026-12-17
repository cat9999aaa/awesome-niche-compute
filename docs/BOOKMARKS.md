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

[← 工作站首页](../README.md) · [工作流](WORKFLOWS.md) · [公开案例](CASEBOOK.md) · [170HX 40G 样卡](170HX-40G.md)
