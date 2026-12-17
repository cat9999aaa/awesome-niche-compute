# 先选模型，再买机器｜本地推理选型

[简体中文](../README.md) · [日本語](../README.ja.md) · [English](../README.en.md) · [한국어](../README.ko.md)

**别先问这台机器有多少 TOPS。先问：我要跑哪个模型？带多少资料进去？多久能开口，输出有多快？整机预算是多少？**

[打开实测筛选器](https://raytone-lab.github.io/awesome-local-inference-recipes/explore.html?level=%E5%AE%9E%E6%B5%8B&lang=zh) · [上游 GitHub](https://github.com/raytone-lab/awesome-local-inference-recipes) · [看 10–500 tok/s 的手感](https://raytone-lab.github.io/awesome-local-inference-recipes/speed.html?lang=en)

## 1. 从数据库筛到能复测的两三套

1. **定模型和量化。** 在筛选器里搜准确的模型名，放宽型号前先说明可以牺牲什么。不能拿 2B 小模型的速度替代 30B 或 70B 的交付承诺。
2. **设整机预算，先看实测。** 筛硬件、引擎、内存和预算，打开候选记录的原始出处。看清价格按单卡还是整机报；多卡不能把单卡价当整机价。按本地报价补齐主机、电源、散热、存储和税运。
3. **单独核对上下文。** 用目标输入长度找原始日志，看模型、量化、KV 缓存、批量和并发是否一致。只写了最大上下文、没有对应实测的，标「待复测」，不要把短提示词的 tok/s 延伸到长文。
4. **先测能不能交付，再比速度。** 固定同一模型、量化、输入集、输出上限和并发，分别记首字等待、单路生成速度、并发总吞吐、峰值内存和失败率。标明系统、驱动、引擎版本和有无投机解码；冷启动、热启动分开记。
5. **候选分三档。** 同条件数据且达标：可安排验收；有跑分但口径不同：候选待复测；只记录能加载或只有估算：不进采购承诺。没有匹配记录就留空，不用不同模型的最高分凑结论。

## 2. 数据摘录：看的是配方，不是硬件排行榜

上游 README 的 **2026-12-15** 快照列出 **15,845 条配置，其中 602 条标为实测**。配置总数不是实测数。下面是按上游字段重排的三个检索起点，均是上游标注的单路文本生成记录，不是本站复测，也不是同模型对打。上下文和首字等待未在这份摘录里确认。

| 候选 | 模型 / 引擎 | 生成速度 | 原始出处 |
| --- | --- | ---: | --- |
| AMD Ryzen AI Max+ 395 128GB | Recursive Flint 40B-A2.5B / Halogen | 98 tok/s | [社区记录](https://www.reddit.com/r/StrixHalo/comments/1xcxjpv/) |
| NVIDIA DGX Spark（单机） | Qwen3.8-Flash-Next / TensorFold（投机解码） | 130.1 tok/s | [发布者记录](https://x.com/Leoskie_L/status/2115262189506535697) |
| Apple M5 Max 128GB | Nemotron-3.5-Lightning-30B-A3B / TensorFold（投机解码） | 279.7 tok/s | [natefriedman 提交记录](https://github.com/sybil-solutions/local-ai-registry/pull/638) |

**Mac 这条能追到的条件：** 原始提交记录了 TensorFold `f38491ee`、4-bit + MTP。256K 是配方设置，测试表给出的上下文为 213,575 tokens。另一次 121,200 tokens 的长文检索通过，表里的 41.6 秒属于那次检索，不是首字延迟。

**接回我们的地图：** [Max+ 395 与 DGX Spark](max395-vs-dgx-spark.md)看软件栈和系统差异；[170HX 40G 样卡](170HX-40G.md)走独立验证，不套用其他显存版本，也不把上游已有历史条目当成本站样卡实测；做生图、视频或数字人请走[工作流](WORKFLOWS.md)，验收每图/每段视频的耗时和成片质量，别用文本 tok/s 代替。

## 3. 给客户的选型单

| 填什么 | 例子（需求示例，不是实测结果） |
| --- | --- |
| 交付任务 / 模型 / 量化 | 本地长文问答；指定模型及 4-bit 权重 |
| 实际输入 / 最大输出 / 同时几个人 | 输入 32K，输出最多 1K，先测单人 |
| 能接受的速度 | 首字 ≤ 10 秒，持续生成 ≥ 30 tok/s |
| 整机预算 / 系统 / 地区 | 人民币含税到手；注明地区，指定 Windows 或 Linux |
| 复测后才填 | 硬件及卡数、软件版本、样本数、内存峰值、耗时、价格日期、原始链接 |

**去重规则：** 同一原始运行记录被转发、翻译或换链接，只留一条；同配置的不同上下文或并发作为同一配方的工况，不再计作不同硬件。版本、精度、后端、卡数或关键测量条件确实不同，就分开标注；缺字段保留未知。

数据来源：**Awesome Local Inference Recipes contributors**，[上游数据库](https://github.com/raytone-lab/awesome-local-inference-recipes)（[Raytone-Lab 的 GitHub 组织页](https://github.com/raytone-lab)列出的 X 账号：[@RaytoneHQ](https://x.com/RaytoneHQ)） · [数据授权说明](https://github.com/raytone-lab/awesome-local-inference-recipes/blob/main/LICENSE-DATA) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。本站只摘取上表三项，重排并补充选型与验收口径；未镜像数据库，原帖和截图没有被重新授权。
