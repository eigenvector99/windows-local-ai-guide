# Windows PC에서 로컬 AI 구축하기

Unsloth Desktop을 기반으로 Windows PC(NVIDIA GeForce·RTX PRO, AMD Radeon, Ryzen AI Max)에서 LLM, 이미지·영상 생성, 에이전트를 설치하고 연결하는 방법을 안내하는 인터랙티브 가이드입니다.

- GPU 종류와 VRAM, 시스템 RAM을 고르면 VRAM과 RAM에 나눠 올라가는 메모리 분할을 계산합니다.
- Hugging Face 공개 API에서 새 모델 목록을 불러와 선택지에 추가할 수 있습니다.
- PowerShell 설치 명령, 로컬 API 예시, 용도별 에이전트 실행 명령을 복사할 수 있습니다.

`index.html` 한 파일로 동작하며, GitHub Pages로 공개합니다. Apple Silicon 맥용은 [맥 버전](https://eigenvector99.github.io/mac-local-ai-guide/)을 참고하십시오.

2026년 12월 11일 기준으로 작성했습니다.

## 저작권

© 2026 cosmosu. 본 가이드라인의 글과 구성에 대한 저작권은 cosmosu에 있습니다. 앱 화면 이미지의 저작권은 각 이미지 아래에 표시한 출처에 있습니다.
