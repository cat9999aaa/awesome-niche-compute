# 你的 AIGC 工作站 · 三条本地创作路线

先选要交付的文件，再看显存。下列数字来自上游文档，适用于各自的模型与运行方式。尚未在 170HX、Ryzen AI MAX+ 395、DGX Spark 或 Arc 上逐机验证。

### 1. 一张主视觉，做成一个短镜头

- **入口**　在本地 ComfyUI 加载 [Z-Image-Turbo 生图模板](https://docs.comfy.org/tutorials/image/z-image/z-image-turbo)，保存 PNG。打开 [Wan2.2 TI2V 5B 模板](https://docs.comfy.org/tutorials/video/wan/wan2_2)，选中 `Load Image` 按 `Ctrl+B` 启用，载入 PNG，先做一次缓慢推镜。
- **硬件与授权**　生图官方给出 16 GB 显存参考。已有图片可直接从视频开始，ComfyUI 预计开启原生卸载后 5B 模板可在 8 GB 显存运行。两项主模型权重均标注 Apache-2.0。[Z-Image 模型卡](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) · [Wan 5B 模型卡](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B)
- **验收**　交付 PNG、可播放视频和两份工作流 JSON。抽查首帧、中间帧、尾帧，确认主体轮廓、颜色和文字稳定。记录分辨率、帧数、峰值显存和完整导出耗时。显存卸载可能增加耗时。

### 2. 一段文案，做成带字幕的数字人口播

- **入口**　用 [Qwen3-TTS 0.6B CustomVoice](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-0.6B-CustomVoice) 的预设音色生成 `voice.wav`。将获授权的人像和音频载入 [Wan2.2 S2V 模板](https://docs.comfy.org/tutorials/video/wan/wan2-2-s2v)，按音频长度配置视频延长节点。剪辑定稿后，用 [Whisper](https://github.com/openai/whisper) 从成片转写字幕。安装 FFmpeg 后可运行 `whisper final.mp4 --model small --language zh --output_format srt`。[命令参数](https://github.com/openai/whisper/blob/main/whisper/transcribe.py)
- **硬件与授权**　Qwen 示例采用 CUDA、BF16 和 FlashAttention 2。Whisper small 约需 2 GB 显存，也可用 CPU。**数字人是最吃显存的一步**。[Wan 官方单卡命令](https://github.com/Wan-Video/Wan2.2#run-speech-to-video-generation) 给出的 S2V-14B 参考为至少 80 GB。ComfyUI 另有 FP8 模板，未给出最低显存。显存不足可先完成配音和字幕。Qwen 与 [Wan S2V 主权重](https://huggingface.co/Wan-AI/Wan2.2-S2V-14B) 为 Apache-2.0，Whisper 代码与权重为 MIT。真人肖像、录音及声音仿制需另行确认授权。
- **验收**　交付 WAV、带声视频和独立 SRT。用一句含人名、数字和停顿的台词试做，回看嘴形、停顿与结尾，核对字幕中的专名和数字，再把 SRT 导回剪辑软件检查时间轴。

### 3. 一张物品照，做成能继续修改的 3D 工程

- **入口**　按 [TripoSR](https://github.com/VAST-AI-Research/TripoSR) 安装依赖，在项目目录运行 `python run.py item.png --output-dir output/ --model-save-format glb`。将 `output/0/mesh.glb` 导入 Blender，修补背面、拆分部件、命名材质，保存 `.blend`，再导出预览用 GLB。[导出参数与路径](https://github.com/VAST-AI-Research/TripoSR/blob/main/run.py) · [Blender glTF 导入导出](https://github.com/KhronosGroup/glTF-Blender-IO)
- **硬件与授权**　TripoSR 官方默认单图约需 6 GB 显存，代码与预训练权重采用 MIT。照片、纹理和第三方素材另核授权。单图背面由模型推断，真实尺寸要靠实测校准，不能直接作为加工依据。
- **验收**　重新打开 `.blend`，单独移动一个部件、修改一种材质。再将 GLB 导入空场景，检查比例、背面和材质。需要真实尺寸时，附上至少一处实测值及单位。

**收录边界**　主模型许可不自动覆盖附加权重、LoRA、插件或输入素材。[MiniMax 语音接口文档](https://platform.minimax.io/docs/api-reference/speech-t2a-websocket) 可证明其提供在线服务。具体版本需有可获取的权重、本地推理说明和许可，才列为可本地部署。

[← 返回地图](../README.md)
