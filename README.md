### 안녕하세요, Android 개발자 조성광입니다 👋

**기기와 맞닿은 Android 앱을 혼자 끝까지 만드는 개발자**입니다.
RF 하드웨어와 펌웨어에서 출발해, 지금은 교육용 AOSP 기기 앱을 기획 해석부터 릴리즈·현장 핫픽스까지 단독으로 맡고 있습니다.

📂 **포트폴리오:** [anthony-jo.github.io](https://anthony-jo.github.io) · [PDF 내려받기](https://anthony-jo.github.io/assets/portfolio-2026.pdf)  
💼 **LinkedIn:** [linkedin.com/in/anthony-jo](https://www.linkedin.com/in/anthony-jo)  
📮 **Email:** zamake@naver.com

---

#### 핵심 역량
- **단독 수행**: 엘포박스 교육용 기기 앱 5개 프로젝트를 혼자 개발·운영 (2025.04 – 현재)
- **AI 협업 개발**: 작업지시서·검증문서를 먼저 쓰고 ChatGPT Codex·Gemini에게 구현을 맡긴 뒤 직접 검증
- **AOSP 기기 앱**: AOSP 10·12·13, 제조사 SDK, Socket.IO, 5개 언어 · 국내 약 400대 기기 탑재
- **Android 모바일 앱**: 핀테크, BLE, 피트니스, IoT(MQTT), Google Play 스토어 배포

#### 대표 프로젝트
| 프로젝트 | 내용 |
|---|---|
| 톡톡보드 webOS | Android 판서 앱을 LG webOS(React·TypeScript)로 약 2주 만에 단독 전환. 3일 만에 안정화 버전 |
| L4Box 런처 | 톡톡박스·톡톡미니용 교육 런처. 콘텐츠 설치·사용시간 제한·LMS 원격제어·QR 사진 전송. GeckoView 웹 엔진을 걷어내 운영 APK 350.86→45.49 MB(약 87% 감소) |
| 톡톡보드 Android | 전자칠판 판서 엔진 내재화, 멀티터치 10포인트, 분할·미러링, PDF 메모리 관리 |
| 트니트니 체조놀이 | 어린이 체조 영상 앱을 첫 커밋부터 상용 버전까지. ExoPlayer·Mux 전환과 재생 품질 계측(시작 중앙값 1.7초·재생 실패율 1.58%, 최근 30일), 5개 언어 음성 안내 |
| 캐시멜로 | 5개국 핀테크 환전 앱. Java→Kotlin, MVP 전환, 신분증 OCR·NFC, 해외 ATM 출금 |
| 위자드랩 | 휴이노 MEMO(BLE 웨어러블), LG Candy(Lifit) App(피트니스), 현대케피코 Molda(공유 전기오토바이) |

#### 개인 프로젝트
**[Tintly](https://github.com/Anthony-Jo/tintly)** · 실시간 카메라 필터 앱 (Android·iOS) · 2026.12 – 진행 중  
출발점은 2026.02 채용 과제(3일)입니다. 업무와 같은 방식(작업지시서 → 검증문서 → AI 에이전트 구현 → 직접 검증)으로 진행하고 문서를 저장소 `docs/`에 공개합니다.
- 화면·상태·설정을 Kotlin Multiplatform 공통 모듈로 공유하고, 카메라·GPU 렌더링·사진 저장처럼 플랫폼 API가 필요한 부분만 분리
- 필터 셰이더 본문 하나를 OpenGL ES와 Metal 양쪽에서 컴파일, iPhone 14 Pro·Galaxy A32에서 기준값과 최대 1/255 차이
- 촬영할 때 렌더링 스레드가 멈추는 시간을 Galaxy A34 약 20ms → 1ms, iPhone 14 Pro 약 32ms → 0.5ms로 단축
- Android APK 12.8MB → 2.0MB(84% 감소) · 테스트 Android·JVM 60개, iOS 시뮬레이터 49개 통과

`Kotlin Multiplatform` `Compose Multiplatform` `CameraX` `OpenGL ES` `Swift` `AVFoundation` `Metal` `Koin`

#### 기술
`Kotlin` `Java` `Coroutines` `Retrofit/OkHttp` `Socket.IO` `Media3/ExoPlayer` `Canvas/Bitmap` `BLE` `MQTT` `React` `TypeScript` `STM32/AVR`
