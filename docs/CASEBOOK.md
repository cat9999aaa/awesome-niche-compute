# AIGC 工作站 · 公开案例 / Public casebook

以下是项目方实测，不是本仓库的自测。仅收录可公开引用的记录；复现时请使用自有、获许可或公开测试素材。

| 任务 / Task | 已有证据 / Evidence | 验收交付 / Acceptance |
| --- | --- | --- |
| **双人采访 → 带说话人的字幕** / Interview to speaker-labelled captions | [Whisper-UI 维护者记录](https://github.com/crazyfire-studio/whisper-ui/issues/14)：gfx1151（Ryzen AI Max+ 395），双人样片完成转写、对齐及分人，得到 44 个词级时间戳。早期 9× 说法已被作者撤回。 | SRT＋校对稿＋词级时间码。抽查人名和说话人切换，不用一条片段推导普遍准确率。 |
| **扫描件 → 可编辑手册** / Scans to an editable handbook | [AMD-AIM 原始结果](https://github.com/AMD-AIM/hunyuan-models/blob/main/HunyuanOCR/accuracy/results.md)：Strix Halo、HunyuanOCR 1B，OmniDocBench v1.6 全部 1,651 页，c2 配置整体分 95.345。并发 2 偏离标准协议；这个分数不代表时延。 | 可编辑文档＋PDF 预览；抽查多栏、表格、公式和页眉。 |
| **单图 → 可剪辑短镜头** / Still image to an editable shot | [TheNoise 性能表](https://github.com/lemonade-sdk/thenoise#performance)：Linux、128 GB Strix Halo，预热后使用 LTX 2.5 Distilled、INT8-ConvRot、8＋3 步；832×480 用时 42.3 秒，1344×768 用时 120.2 秒。不是成片全流程用时。 | 剪辑级素材＋MP4 预览，保留种子、模型、输入及提示词；在剪辑软件里重开。 |

[← 返回地图](../README.md)