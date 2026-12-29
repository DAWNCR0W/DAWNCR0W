[프로필 홈](https://github.com/DAWNCR0W) · **한국어** · [English](./README.en.md) · [LinkedIn](https://www.linkedin.com/in/donghyeok-seo/) · [Hugging Face](https://huggingface.co/dawncr0w)

# 서동혁

**[모빌리전트](https://mobiligent.io/) AI Lab · 기술 리드** · 2026년 11월 – 현재

iOS를 중심으로 모바일 앱을 개발해 왔습니다. 인터넷이 끊겨도 길을 찾을 수 있는 여행 앱부터 전통시장 점주가 주문서를 출력하는 앱까지, 사람들이 실제로 앱을 쓰는 환경에 맞춰 기능을 만들어 왔습니다.

요즘은 AI 에이전트가 문서를 편집하고 앱 화면을 직접 조작할 수 있도록 돕는 도구를 만듭니다. **ByteRove**라는 이름으로 iPhone, iPad, Mac용 게임도 출시했습니다.

## 오픈소스

### [AFFiNE MCP Server](https://github.com/DAWNCR0W/affine-mcp-server)

AI 도구를 AFFiNE Cloud와 직접 호스팅한 AFFiNE에 연결하는 커뮤니티 MCP 서버를 개발하고 유지보수합니다. 문서와 데이터베이스를 검색하고, 편집할 내용을 미리 확인한 뒤 반영할 수 있습니다. 사용자가 제보한 문제를 함께 재현하고 [릴리스 노트](https://github.com/DAWNCR0W/affine-mcp-server/releases)에 수정 내용과 확인 방법을 남깁니다.

2026년 11월 28일부터 12월 27일까지 [npm 다운로드 7,216회](https://api.npmjs.org/downloads/point/2026-11-28:2026-12-27/affine-mcp-server)를 기록했습니다.

### [iOS Simulator MCP](https://github.com/DAWNCR0W/ios-simulator-mcp)

macOS 접근성 API와 `simctl`을 연결한 Python 서버입니다. AI 에이전트가 iOS 시뮬레이터의 화면 구조를 읽고 버튼을 누르거나 텍스트를 입력할 수 있습니다. 화면 전환 속도가 달라도 테스트가 동작하도록 특정 요소가 나타날 때까지 기다리고 상태를 확인하는 기능을 넣었습니다.

| 프로젝트 | 구현한 기능 |
| --- | --- |
| [SeaLegs](https://github.com/DAWNCR0W/SeaLegs) | Swift와 Metal로 만든 macOS 게임 오버레이입니다. 기기에서 화면 움직임을 분석해 가장자리 음영을 조절합니다. |
| [A11yKit](https://github.com/DAWNCR0W/A11yKit) | VoiceOver, Dynamic Type, 색상 대비를 점검하고 접근성 보고서를 만드는 Swift 라이브러리입니다. |
| [SwiftMicroInteractions](https://github.com/DAWNCR0W/SwiftMicroInteractions) | 버튼을 누르는 등의 동작에 햅틱, 소리, 애니메이션을 함께 적용하는 Swift 라이브러리입니다. |
| [TermGlide](https://github.com/DAWNCR0W/TermGlide) | Chrome이나 Chromium이 렌더링한 웹페이지를 터미널에 표시하는 Rust 브라우저입니다. |

## 앱과 게임

- **[BEAT FM](https://apps.apple.com/kr/app/beat-fm/id6846760130)** · iPhone, iPad — 첫 생방송 직전 시간이 멈춰 버린 고양이 DJ 보리의 이야기입니다. 34곡을 연주하고, 나만의 채보를 만들어 공유할 수 있습니다.
- **[타마도치](https://apps.apple.com/kr/app/%ED%83%80%EB%A7%88%EB%8F%84%EC%B9%98/id6812174530?mt=12)** · macOS — 일하는 동안 Dock 옆에 머무는 작은 픽셀 반려동물입니다. 밥을 주고 방을 청소하며 자라는 모습을 지켜볼 수 있습니다.
- **포잇(Poit)** · iOS, Spring Boot — 식사 사진에서 음식별 영양 정보를 분석하고 기록하는 앱의 iOS 클라이언트와 백엔드를 개발했습니다. [Android 배포 페이지](https://play.google.com/store/apps/details?id=net.ifmain.poit.aos&hl=ko)

<details>
<summary>이전에 만든 작은 프로젝트</summary>

- **Pixel World · [타임메인](https://time.ifmain.net)** — 이미지 편집 도구 모음과 티켓 예매를 위한 서버 시간 조회 서비스를 Flask로 개발하고 직접 호스팅했습니다.
- **QRReader · Note Now** — QR 코드의 링크를 여는 앱과 다른 앱 위에 메모하거나 그림을 그릴 수 있는 Android 앱을 만들었습니다.
- **T-Messenger** — 교내 메신저 개발팀을 이끌고 Socket.IO 기반 통신 모듈을 구현했습니다.

</details>

## 로컬 언어 모델

[CrowQwen](https://huggingface.co/dawncr0w)을 만들면서 Qwen3.5 4B를 한국어·영어 대화, 코드 작성, 도구 호출에 맞춰 미세 조정했습니다. Apple Silicon용 MLX와 llama.cpp용 GGUF 형식으로 변환한 뒤에도 도구 호출이 작동하는지 점검했습니다.

[Neural Weight Lab](https://github.com/DAWNCR0W/neural-weight-lab)에서는 가중치 하나를 바꿔 모델의 예측이 어떻게 달라지는지 비교할 수 있습니다. [dflasher](https://github.com/DAWNCR0W/dflasher)는 추론 속도를 높이기 위해 다음 토큰을 미리 제안하는 소형 모델을 학습하고 평가하는 실험용 도구입니다.

## 이전 경력

| 회사 · 제품 | 맡은 일 |
| --- | --- |
| 한빛앤 · [한빛+](https://apps.apple.com/kr/app/%ED%95%9C%EB%B9%9B/id6758975480) | 한빛앤에서 선임 소프트웨어 엔지니어로 일하며 React Native와 Expo로 첫 모바일 앱을 출시했습니다. 앱 서명과 EAS 빌드를 구성하고 Firebase App Distribution으로 QA용 앱을 배포하는 절차를 마련했습니다. |
| 에임 · AIM | Client Lead로 Flutter 기반 AIM Global의 투자·계약 기능을 개발하고 코드 리뷰 기준을 정리했습니다. [iOS](https://apps.apple.com/kr/app/%EC%83%81%EC%9C%84-1-%EC%9E%90%EC%82%B0%EA%B4%80%EB%A6%AC-aim/id1054938992)와 [Android](https://play.google.com/store/apps/details?id=co.getaim.android) 앱의 비정상 종료 원인을 분석하고 수정했습니다. |
| 스틸리언 · [AppSuit Premium](https://stealien.com/products/appsuit/premium) | 앱수트 iOS 팀에서 모바일 보안 SDK를 개발했습니다. 여러 운영체제에서 함께 쓰는 C++ 코어를 만들고 Objective-C와 Swift 앱에서 사용할 수 있도록 연결했습니다. |
| 위주 · 놀러와요 시장 | iOS 개발을 총괄했습니다. 사용자 앱의 네이티브 화면과 웹 화면 사이의 전환을 재설계하고, Swift로 점주·배달·크루 앱과 Bluetooth 프린터 출력 기능을 개발했습니다. |
| 원모아시스템 · SaveZone, OnemoaPoint | iOS·Android 앱에 영상 시청 리워드를 구현하고 Flutter 앱에 로그인과 결제를 연동했습니다. Electron 주문 관리 앱의 실시간 알림과 자동 업데이트도 개발했습니다. |
| 누아 · [TripAI](https://play.google.com/store/apps/details?id=net.nuua.tripai), [Korea Tour](https://apps.apple.com/us/app/korea-tour-offline-map-metro/id897942673) | 네트워크 없이도 대중교통 경로를 계산하는 알고리즘을 Objective-C로 개발했습니다. 한국·일본 여행 앱에 OpenStreetMap 기반 오프라인 지도와 다국어 지원을 구현했습니다. |

## 특허와 수상

가상 보안 키패드 기술을 공동발명했습니다. 같은 발명이 [대한민국 제10-2587115호](https://patents.google.com/patent/KR102587115B1/ko)와 [일본 제7554422호](https://patents.google.com/patent/JP7554422B1/ja)로 등록됐습니다.

- **2017 스마트관광 앱개발 공모전 대상 · 한국관광공사 사장상** — 나이디어(NIDEA) 팀에서 [뉴픽케이션](https://www.newsis.com/view/NISX20171129_0000161849)의 Android 앱과 서버 통신 모듈을 개발했습니다.
- **2017 제3회 글로벌 이노베이터 페스타 메이커톤 동상 · 대구디지털산업진흥원장상** — Azure 기반 응급환자 이송 지원 시스템의 Android 앱 개발에 참여했습니다.
- **2017 ABLETHON 유니티 코리아상** — 시각장애인을 위한 모바일 앱을 팀으로 개발했습니다.

## 학력과 교육

- **컴퓨터공학 학사** · 국가평생교육진흥원 [독학학위제](https://bdes.nile.or.kr/nile/exam/nExam2_1.do)
- **대구소프트웨어마이스터고등학교** · 소프트웨어개발과 졸업. 2019년 모교에서 Java와 Kotlin을 활용한 Android 앱 개발 특강을 진행했습니다.
- **정보처리기사** · 한국산업인력공단, 2024년 6월
- **Getting Started with Google Kubernetes Engine** · 2019년 8월 과정 수료
