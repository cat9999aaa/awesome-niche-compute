# 나만의 AIGC 워크스테이션

[简体中文](README.md) · [日本語](README.ja.md) · [English](README.en.md) · [한국어](README.ko.md)

![DASHEN LAB / AIGC Workstation](assets/workstation.svg)

먼저 납품물을 정하고 장비를 고르세요. 다시 실행할 수 있는 작업 흐름, 장비 사례, 검증 범위를 정리했습니다.

| 만들 결과물 | 시작점 |
| --- | --- |
| 모델과 예산으로 장비 고르기 | [실측 데이터베이스·비교 절차·선정 양식(중국어)](docs/INFERENCE-SELECTOR.md) |
| 이미지 → 짧은 영상 | [대표 이미지, 짧은 영상과 재실행 가능한 워크플로](docs/WORKFLOWS.md) |
| 음성 → 아바타 → 자막 | [WAV, 영상 및 편집기에 다시 불러올 수 있는 SRT](docs/WORKFLOWS.md) |
| 사진 → 편집 가능한 3D | [다시 열 수 있는 Blender 프로젝트, GLB, 치수 확인](docs/WORKFLOWS.md) |
| 인터뷰·스캔·영상 | [1차 출처가 있는 공개 사례 3개](docs/CASEBOOK.md) |
| 170HX 40G 샘플 | [소유자 보고. 실사용 메모리와 연속 부하는 미검증](docs/170HX-40G.md) |
| [워크스테이션 북마크](docs/BOOKMARKS.md) | 수집한 프로젝트와 실험 기록 |

**하드웨어 선택:** [Ryzen AI MAX+ 395 ↔ DGX Spark](docs/max395-vs-dgx-spark.md)

[초판 보기](https://github.com/cat9999aaa/awesome-niche-compute/blob/78c8c038221e8ae6014a58a07ef0aec94457125f/README.ko.md)

## 2026–2027 니치 컴퓨팅 지도

![Awesome Niche Compute: 2026–2027](assets/cover.svg)

CMP 170HX, Ryzen AI MAX+ 395, DGX Spark, Optane, Intel Arc, 엣지 기기를 위한 실무 가이드입니다. 활용 목적, 참여 방법, 근거의 범위를 적었습니다. 2026-12-15 확인. 등재는 구매 추천, 운영 인증, 상용 라이선스를 뜻하지 않습니다.

## 🧰 하드웨어와 커뮤니티

- **[Club CMP 170HX](https://github.com/PixelML/club-170hx)** — 170HX 단일·멀티 GPU 실측. 보드 모델과 민감 정보를 가린 로그를 첨부해 이슈를 등록하세요.
- **[CMP 170HX Technical Wiki](https://github.com/Consensus-Protocol/cmp170hx)** — HBM·PCIe·펌웨어 기술 위키. 다른 보드 리비전에 결과를 일반화하지 마세요.
- **[amperegen · sunjeewa](https://github.com/sunjeewa/amperegen)** — CUDA 특화 추론. 릴리스, 양자화, 컨텍스트, 추측 디코딩 설정을 확인하세요.
- **[Framework Strix Halo Community](https://community.frame.work/t/amd-strix-halo-ryzen-ai-max-395-gpu-llm-performance-tests/72521)** — Strix Halo 실측 스레드. 가입 후 기종, 커널, 백엔드를 적어 게시하세요.
- **[AMD ROCm Compatibility Matrix](https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html)** — 공식 호환표. gfx1151, OS, 워크로드를 확인하세요. 개별 모델 실측을 보장하지 않습니다.
- **[DGX Spark / GB10 Forum · @NVIDIAAIDev](https://forums.developer.nvidia.com/c/accelerated-computing/dgx-spark-gb10)** — 공식 포럼. NVIDIA Developer 계정으로 로그인해 DGX OS, 이미지 태그, 토폴로지를 적으세요.
- **[DGX Spark Playbooks](https://build.nvidia.com/spark)** — 공식 배포·듀얼 노드 가이드. 단일 노드 기준을 먼저 잡으세요.
- **[Spark Arena · @spark_arena](https://huggingface.co/sparkarena)** — GB10 커뮤니티 실측. sparkrun README에서 참가하거나 레시피를 제출하세요.
- **[spark-vllm-docker · eugr](https://github.com/eugr/spark-vllm-docker)** — Spark 단일·클러스터용 vLLM 컨테이너. README, 태그, 이슈를 확인하세요.
- **[ServeTheHome](https://forums.servethehome.com/)** — 기업용 SSD, 옵테인, 서버, NIC. 가입 후 해당 게시판에 질문하세요.
- **[Proxmox Support Forum](https://forum.proxmox.com/)** — 중고 워크스테이션 가상화·패스스루. 호스트 버전과 토폴로지를 함께 올리세요.
- **[Intel Optane / Intel Arc](https://www.intel.com/content/www/us/en/support/articles/000028273/technologies/memory-and-storage.html)** — Intel SSD·영구 메모리 공식 목록. Arc는 llama.cpp SYCL 문서를 따로 보세요.

## ⚙️ 로컬 추론과 엣지

- **[Lemonade](https://github.com/lemonade-sdk/lemonade)** — 로컬 모델 서빙. OS별 백엔드를 확인하고 README의 Discord·Issues를 이용하세요.
- **[FastFlowLM](https://github.com/ROCm/FastFlowLM)** — AMD NPU 런타임. 모델 목록과 측정 범위를 확인하세요. Discord는 README에 있습니다.
- **[Strix Halo Toolboxes · kyuz0](https://github.com/kyuz0/amd-strix-halo-toolboxes)** — Linux ROCm/Vulkan 컨테이너. 이미지 태그를 고정하고 버전별 문제를 이슈로 남기세요.
- **[Gufo](https://github.com/gufo-org/gufo)** — ROCm, 긴 컨텍스트, 멀티 노드 실험 PR을 추적하세요. 실험 브랜치는 운영 기준이 아닙니다.
- **[Strata](https://github.com/Niko1221/Strata)** — OS, 엔진 버전, 모델 호환성을 확인하세요. Windows HIP는 NPU 실행과 다릅니다.
- **[llama.cpp / SYCL](https://github.com/ggml-org/llama.cpp/blob/master/docs/backend/SYCL.md)** — Arc, GGUF, 엣지 추론의 기준선. 업스트림 Discussions에서 설정을 비교하세요.
- **[vLLM · @vllm_project](https://github.com/vllm-project/vllm)** — 서빙·부하 테스트. 호환성 확인 후 꼬리 지연을 측정하세요. 포럼·Slack은 README에 있습니다.
- **[Qwen 4 · @Alibaba_Qwen](https://github.com/QwenLM/Qwen4)** — 모델 카드·양자화·배포 자료. 활성 파라미터 수와 전체 가중치 용량은 다릅니다.
- **[qwen4-phone](https://github.com/off-grid-ai/qwen4-phone)** — 전문가 캐시를 활용한 Android CPU 실험. Pixel TPU 결과가 아닙니다.
- **[Google Tensor SDK](https://developers.google.com/edge/tensor-sdk/lgt-skill)** — Pixel TPU 컴파일·벤치마크. 대조군, 서브그래프, 전체 모델을 구분하세요.

## 🎬 영상·음성·3D

- **[ComfyUI · @ComfyUI](https://github.com/Comfy-Org/ComfyUI)** — 이미지·영상 워크플로. 노드 버전, 모델 라이선스, 전체 내보내기 시간을 기록하세요.
- **[Qwen3-ASR · @Alibaba_Qwen](https://github.com/QwenLM/Qwen3-ASR)** — 중국어 ASR·정렬. 실제 음성으로 교정 시간과 자막 가져오기를 검증하세요.
- **[Qwen-SVG · @Alibaba_Qwen](https://github.com/QwenLM/Qwen-SVG)** — 편집 가능한 SVG·애니메이션. 코드 렌더링과 픽셀 확산을 구분하세요.
- **[Blender glTF I/O](https://github.com/KhronosGroup/glTF-Blender-IO)** — 3D 납품 경로. GLB는 보기용, 편집 가능한 형상·치수 근거는 원본에 보존하세요.

## 🏭 기업 도입과 거버넌스

- **[MCP Specification](https://modelcontextprotocol.io/specification)** — 도구·리소스 연결 규격. 최소 권한, 감사, 승인부터 적용하세요.
- **[A2A Specification](https://a2a-protocol.org/latest/specification/)** — 에이전트 탐색·작업 인계 규격. Agent Card는 권한이나 결제 증빙이 아닙니다.
- **[LiteLLM Gateway](https://docs.litellm.ai/docs/proxy/virtual_keys)** — 게이트웨이, 프로젝트 키·예산. 사용량 집계와 장애 대응을 실제로 검증하세요.
- **[OpenTelemetry GenAI](https://opentelemetry.io/docs/specs/semconv/gen-ai/)** — 모델·지연·실패 추적. 추적 ID는 남기되 고객 원문 프롬프트는 기본 수집하지 마세요.

## 🧪 검수할 수 있는 작업 하나부터
- 구형 가속기: 같은 모델로 카드 한 장과 두 장을 비교합니다. 적재 여부, 첫 토큰 시간, 요청별 생성 속도, 동시 처리 시 꼬리 지연을 기록합니다.
- 통합 메모리: OS·백엔드를 고정하고 같은 스크립트로 CPU·GPU·NPU를 비교합니다. 로그 없이 NPU를 사용했다고 판단하지 않습니다.
- 기업: 업무 하나, 책임자 한 명과 사람이 정답을 판정한 표본을 고릅니다. 블라인드 비교 후 읽기 전용으로 시험합니다. 예산·권한·근거가 어긋나면 사람에게 돌리고, 통과 건당 비용·재작업·롤백을 기준으로 검수합니다.

## 🔓 공개 가중치와 폐쇄형 서비스
170HX 기록과 Spark 공개 레시피는 실패도 다음 엔지니어가 조사할 수 있게 만듭니다. Anthropic 공동 창업자 겸 CEO Dario Amodei는 최첨단 AI의 위험을 공개적으로 논의하고 규제와 일부 반도체 수출 통제를 옹호했습니다. 위험은 따져봐야 합니다. 다만 소수 업체의 호스팅 API가 업계 전체의 안전 경계가 되는 데 반대합니다. 누가 독립 감사를 할 수 있고, 공급사 없이 어떻게 복구하는지 물어야 합니다.

OpenAI는 Apache 2.0으로 gpt-oss 가중치를 공개했습니다. 공개 가중치가 전체 학습 데이터와 과정의 공개를 뜻하지는 않습니다. 호스팅 전용 시스템에는 버전 고정, 로그 내보내기, 타사 또는 오프라인 이동 시험이 필요합니다. 두 회사 모두 계약에 이런 답을 명시할 수 있어야 합니다.

## 🤝 함께 지도를 채워 주세요
유용하면 Star 또는 공유를 부탁드립니다. 1차 출처, 확인 가능한 저자, 장비, 버전, 측정 조건과 실패 사례를 첨부해 Issue나 PR을 열어 주세요. 자격 증명, 고객 자료, 출처가 다른 성능 수치는 올리지 않습니다.

- [Dario Amodei — The Adolescence of Technology](https://darioamodei.com/essay/the-adolescence-of-technology) · [Anthropic leadership](https://investor.anthropic.com/leadership-governance/co-founders-executives/default.aspx)
- [OpenAI — Introducing gpt-oss](https://openai.com/index/introducing-gpt-oss/)

[Contributing](CONTRIBUTING.md) · [Source and account verification](docs/SOURCES.md)
