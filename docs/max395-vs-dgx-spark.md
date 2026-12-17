# 你的 AIGC 工作站｜Ryzen AI Max+ 395 与 DGX Spark

[简体中文](../README.md) · [日本語](../README.ja.md) · [English](../README.en.md) · [한국어](../README.ko.md)

[返回《2026~2027 可以收藏的冷门算力地图！》](https://github.com/cat9999aaa/awesome-niche-compute)

资料核对日期为 2026-12-17。

**如果工作站还要承担 Windows 桌面、剪辑和日常开发，优先研究 Max+ 395。已有 CUDA、vLLM 或 NVIDIA 容器工作流，希望部署独立推理服务，优先研究 DGX Spark。** 两者都值得用自己的模型和任务复测。

先锁定具体模型和预算？用[本地推理选型](INFERENCE-SELECTOR.md)查实测，再回来看这两台的部署差异。

## 一、先看官方规格

| 项目 | AMD Ryzen AI Max+ 395 | NVIDIA DGX Spark |
|---|---|---|
| 产品形态 | 处理器平台，整机配置由厂商决定 | GB10 桌面 AI 系统 |
| CPU | x86-64，16 核 32 线程 | Arm，20 核 |
| GPU | Radeon 8060S，RDNA 3.5，`gfx1151` | Blackwell，支持 FP4 Tensor Core |
| 统一内存 | 最高 128 GB LPDDR5X-8000 | 128 GB，另有合作厂商提供的 64 GB 版本 |
| 内存带宽 | 理论 256 GB/s，按 256 bit × 8000 MT/s ÷ 8 计算 | 官方标称 273 GB/s |
| 操作系统 | Windows 11、Linux，具体软件支持按版本核查 | 基于 Ubuntu 的 NVIDIA DGX OS，Arm64 |
| AI 峰值指标 | NPU 最高 50 TOPS，整个平台最高 126 TOPS | FP4 稀疏计算最高 1 PFLOP |

AMD 的 NPU TOPS 和 NVIDIA 的稀疏 FP4 峰值采用不同计算口径，无法用比例推算模型生成速度。

官方资料见 [AMD 产品规格](https://www.amd.com/en/products/processors/laptop/ryzen/ai-300-series/amd-ryzen-ai-max-plus-395.html)、[AMD GPU 架构表](https://rocm.docs.amd.com/en/latest/reference/gpu-specs.html)、[DGX Spark 硬件指南](https://docs.nvidia.com/dgx/dgx-spark/hardware.html)、[NVIDIA 不同容量配置](https://www.nvidia.com/en-us/products/workstations/dgx-spark/) 和 [DGX OS 指南](https://docs.nvidia.com/dgx/dgx-spark/dgx-os.html)。

## 二、128 GB 到底能装多大的模型？

两台机器的 CPU 和 GPU 都会使用统一内存。计算容量时，需要同时预留模型权重、KV 缓存、运行时缓冲区、操作系统和其他应用的空间。

AMD 介绍的最高 96 GB VGM 来自 128 GB 统一内存中的划拨。Linux 还涉及动态共享内存和 GTT，具体可用容量受固件、内核、驱动和后端影响。[AMD VGM 说明](https://www.amd.com/en/blogs/2025/amd-ryzen-ai-max-395-processor-breakthrough-ai-.html) · [AMD SMI 内存说明](https://rocm.docs.amd.com/projects/amdsmi/en/latest/how-to/amdsmi-cli-tool.html)

用公开权重文件做一个起点。

| 模型 | 量化 | 单个权重文件大小 |
|---|---|---:|
| [Qwen3-32B](https://huggingface.co/Qwen/Qwen3-32B-GGUF/tree/main) | Q4_K_M | 19.8 GB |
| 同上 | Q8_0 | 34.8 GB |
| [Qwen3.5-27B](https://huggingface.co/unsloth/Qwen3.5-27B-GGUF/blob/main/Qwen3.5-27B-Q4_K_M.gguf) | Q4_K_M | 16.7 GB |
| [gpt-oss-20b](https://huggingface.co/ggml-org/gpt-oss-20b-GGUF/tree/main) | MXFP4 | 12.1 GB |
| [gpt-oss-120b](https://huggingface.co/ggml-org/gpt-oss-120b-GGUF/tree/main) | MXFP4 | 63.4 GB |

文件大小只反映下载和存储需求。比如 64 GB 机器面对 63.4 GB 权重，不能据此认定还有足够空间稳定运行。

- **GGUF** 是文件格式，Q4_K_M 和 Q8_0 是其中常见的量化方案。
- **MXFP4 和 NVFP4** 使用不同格式，必须核对模型、引擎及内核支持。
- **MoE 模型** 的每步活跃参数用于理解计算量，常驻权重仍要按实际加载量核算。以 gpt-oss-120b 为例，官方标明总参数约 117B，每步活跃约 5.1B。[OpenAI 模型卡](https://huggingface.co/openai/gpt-oss-20b)
- **长上下文和并发** 会进一步占用内存。权重量化与 KV 缓存精度应分别记录。

## 三、Windows 和 Linux 怎么跑？

| 平台 | 建议起步路线 | 需要核对 |
|---|---|---|
| Max+ 395 · Windows 11 | Lemonade 或 llama.cpp，先跑 Vulkan，再测 ROCm | 驱动、引擎版本、实际 GPU 卸载层数 |
| Max+ 395 · Linux | llama.cpp Vulkan 与 HIP/ROCm 分别测试 | `gfx1151`、内核、ROCm、VGM/GTT、容器标签 |
| DGX Spark · Linux | llama.cpp CUDA 跑 GGUF，vLLM 测服务并发 | DGX OS、CUDA、Arm64 镜像、模型量化支持 |
| Windows 电脑连接 Spark | NVIDIA Sync 或 SSH 远程运行服务 | 计算实际运行在 Spark 上，记录网络及客户端延迟 |

AMD 的 Windows 和 Linux 支持矩阵分别列出了 Max+ 395。Windows 版 PyTorch 所含 ROCm 组件存在明确的范围限制，安装时应核对对应版本。Lemonade 也提供 Windows、Linux 的 Vulkan 和 ROCm 后端。

[AMD Windows 支持矩阵](https://rocm.docs.amd.com/projects/radeon-ryzen/en/latest/docs/compatibility/compatibilityryz/windows/windows_compatibility.html) · [AMD Linux 支持矩阵](https://rocm.docs.amd.com/projects/radeon-ryzen/en/latest/docs/compatibility/compatibilityryz/native_linux/native_linux_compatibility.html) · [Lemonade 后端说明](https://lemonade-server.ai/docs/guide/configuration/llamacpp/)

Spark 官方提供 CUDA 版 llama.cpp 和 vLLM 部署教程。迁移现有 NVIDIA 工作流前，先确认依赖包和容器提供 Arm64 构建。

[CUDA 与 llama.cpp](https://build.nvidia.com/spark/llama-cpp) · [vLLM 与 NVFP4](https://build.nvidia.com/spark/vllm/advanced) · [NVIDIA Sync](https://docs.nvidia.com/dgx/dgx-spark/nvidia-sync.html)

NPU 需要单独验证模型和执行后端。只有 GPU 运行日志时，成绩归入 GPU。

## 四、第三方实测

### 同一组模型，两台机器

[BAEM1N 的跨平台测试](https://github.com/BAEM1N/llm-bench) 使用 llama.cpp 和相同 GGUF 权重，单路运行，预热一次、测量五次取中位数。AMD 测试机为 HP Z2 Mini G1a，128 GB 统一内存，其中划拨 96 GB 给 GPU。Spark 为 128 GB 版本。

下表为 Track B 的 `gen-512` 生成速度，单位为 token/s。

| Qwen3.5 模型 | 量化 | Max+ 395 | DGX Spark |
|---|---|---:|---:|
| 9B | Q4_K_M | 32.6 | 36.8 |
| 27B | Q4_K_M | 10.3 | 11.5 |
| 35B-A3B | Q4_K_M | 58.0 | 59.6 |
| 122B-A10B | Q4_K_M | 22.9 | 21.7 |
| 27B | Q8_0 | 7.1 | 7.6 |
| 35B-A3B | Q8_0 | 50.8 | 52.6 |

处理长文时，差异会改变。该实验在 Qwen3.5-35B-A3B Q4_K_M 的 16K 输入测试中，Max+ 395 的预填充速度为 960 token/s，Spark 为 1,696 token/s。两台机器逐字生成速度接近，处理大段输入的时间却不同。

复现前可查看 [AMD 测试配置](https://github.com/BAEM1N/llm-bench/blob/main/config.ryzen-ai-trackB.yaml) 和 [Spark 测试配置](https://github.com/BAEM1N/llm-bench/blob/main/config.dgx-spark.yaml)。

### 换后端和量化，结果会怎样？

下面是 nabe2030 在两项独立实验中使用 Qwen3.5-27B 得到的结果。

| 机器与后端 | 权重 | pp512 输入速度 | tg128 生成速度 |
|---|---|---:|---:|
| Max+ 395 · Vulkan | Q4_K_M | 365.08 | 12.67 |
| Max+ 395 · HIP | Q4_K_M | 366.46 | 12.05 |
| DGX Spark · CUDA | Q4_K_M | 820.68 | 11.94 |
| DGX Spark · CUDA | BF16 | 860.67 | 4.50 |

单位均为 token/s。`pp512` 测量处理 512 个输入 token 的吞吐，`tg128` 测量生成 128 个 token 的吞吐。

- [AMD 原始实验](https://github.com/nabe2030/hip-vs-vulkan-evo-x2) 使用 GMKtec EVO-X2、128 GB 内存、96 GB VGM、Ubuntu 26.04、ROCm 7.2.2、llama.cpp b8966，重复三次。输入扩大至 16K 后，HIP 为 293.26 token/s，Vulkan 为 247.11 token/s。
- [Spark 原始实验](https://github.com/nabe2030/dense-27b-31b-dgx-spark) 使用 128 GB DGX Spark、DGX OS、CUDA 13.0、llama.cpp b8922，短输入测试重复五次。Q4_K_M 权重为 15.58 GiB，BF16 为 50.10 GiB。

两项实验的软件版本、批处理参数和重复次数不同，适合观察各自平台内部的变化。跨机器比较优先参考前一组受控实验。

以上结果只涉及文本推理。ComfyUI 生图、视频扩散、语音转写和训练需要分别测试。

### 本人实测

本页暂未收录作者本人完成并附有原始日志的测试。欢迎提交可以独立复现的记录。

## 五、自己跑一次

建议先用同一份 [Qwen3.5-27B-Q4_K_M.gguf](https://huggingface.co/unsloth/Qwen3.5-27B-GGUF/blob/main/Qwen3.5-27B-Q4_K_M.gguf) 作为共同基线。

核对时该文件的 SHA-256 为 `84b5f7f112156d63836a01a69dc3f11a6ba63b10a23b8ca7a7efaf52d5a2d806`。

两台机器使用相同的 llama.cpp 提交版本，分别构建所需后端。先核对设备列表，再运行测试。

```bash
llama-bench --list-devices
llama-bench -m Qwen3.5-27B-Q4_K_M.gguf -ngl 99 -fa on -ctk f16 -ctv f16 -b 2048 -ub 512 -p 512,4096,16384 -n 128 -r 5 -o json > bench.json
```

多后端构建可用 `-dev` 指定设备列表中的实际名称。Windows 使用对应的 `llama-bench.exe`。不同版本的参数可能变化，运行前检查 `--help`。[llama-bench 上游说明](https://github.com/ggml-org/llama.cpp/blob/master/tools/llama-bench/README.md)

这是一套新测试基线，与上述历史实验的命令有区别。测试时保留原始 JSON 和启动日志，检查实际卸载层数。对不支持的参数或失败测试如实记录。

提交结果时至少附上以下内容。

```text
整机型号 / 内存容量 / 功耗模式
系统 / 内核 / 驱动 / GPU 后端
引擎版本 / Git commit / 容器标签
模型文件 / SHA-256 / 权重量化 / KV 精度
上下文 / 并发 / 批量 / Flash Attention / GPU 卸载层数
pp512 / pp4096 / pp16384 / tg128
峰值内存 / 是否发生交换或 OOM
首字延迟 / 完整响应时间 / 输出质量
命令 / 原始日志 / 失败条件
```

`llama-bench` 不含分词和采样时间。实际服务还要测首字延迟、端到端响应时间和并发尾延迟。测试创作工作流时，记录从提交任务到成品导出的完整耗时。

## 六、到哪里找人一起测？

| 社区 | 如何加入和参与 |
|---|---|
| [Framework Strix Halo 性能讨论](https://community.frame.work/t/amd-strix-halo-ryzen-ai-max-395-gpu-llm-performance-tests/72521) | 注册论坛，在原帖回复，附整机、系统、后端和日志。 |
| [lhl 的 Strix Halo 测试](https://github.com/lhl/strix-halo-testing/blob/main/llm-bench/README.md) | 查看模型、参数和不同上下文长度的实验，再提交复现差异。 |
| [kyuz0 Strix Halo Toolboxes](https://github.com/kyuz0/amd-strix-halo-toolboxes) | 按镜像标签复现 Linux 后端，通过 Issues 反馈异常。 |
| [NVIDIA DGX Spark / GB10 论坛](https://forums.developer.nvidia.com/c/accelerated-computing/dgx-spark-gb10/719) | 使用 NVIDIA Developer 账号参与，提供 DGX OS、CUDA、镜像和单机或多机配置。 |
| [Spark Arena](https://huggingface.co/sparkarena) | 从项目主页的 Discord 入口加入，查榜单和公开配方，再提交可复现结果。 |
| [NVIDIA Spark Playbooks](https://build.nvidia.com/spark) | 先跑官方单机示例，确认工作负载后再研究多机部署。 |
| [冷门算力地图 Issues](https://github.com/cat9999aaa/awesome-niche-compute/issues) | 欢迎提交成功或失败的测试，附原始公开出处和已脱敏的日志。 |

[贡献指南](../CONTRIBUTING.md) · [来源与账号核验](./SOURCES.md)
