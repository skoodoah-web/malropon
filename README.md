# 말로폰

말로 시키면 아이폰을 대신 눌러 주는 앱. [Mobile Dive](https://github.com/PallavAg/mobile-dive)와 [SkyDive-iOS](https://github.com/MasLCH957/SkyDive-iOS)를 바탕으로 만든 한국어판.

> "샘한테 10분 늦는다고 문자해 줘"

## 원본과 다른 점
- 한글 입력: 두벌식 자판 신호로 바로 입력. 로마자 변환이나 후보 고르기 없음
- 한국어 짧은 명령: 멈춰, 계속, 홈으로 가, 뒤로 가, 카톡 열어 줘
- AI: Gemini와 Claude를 기본 제공. OpenAI, OpenRouter, 직접 입력도 가능
- 은행·결제·인증 앱은 열기 전에 멈춤 (설정에서 변경)
- 주요 화면 한국어

## 준비물
iOS 27 이상 아이폰, 무료 Apple 계정, [Clash Mi](https://apps.apple.com/kr/app/clash-mi/id6744321968), AI API 키

## 빌드
이 저장소의 Actions 탭 → **말로폰 빌드** → Run workflow. 끝나면 `malropon`에서 `malropon.ipa`를 받는다. 맥은 필요 없다.

한국어 부분만 시험: `bash Tests/Korean/run.sh`

## 설치
1. `malropon.ipa`를 무료 Apple 계정으로 서명해 아이폰에 넣는다. 서명은 7일마다 다시 한다.
2. 설정 → 일반 → VPN 및 기기 관리에서 개발자를 신뢰한다.
3. Clash Mi에 `https://raw.githubusercontent.com/skoodoah-web/malropon/main/malropon.yaml` 을 설정으로 추가하고 연결한다. (LocalDevVPN은 2026년 12월 App Store에서 내려감. 이미 설치돼 있으면 그대로 써도 됨)
4. 말로폰에서 **아이폰 연결**을 누르고, 설정 → 개인정보 보호 및 보안 → 개발자 모드에서 승인한다.
5. **연결 확인**과 **한 번 눌러 보기**가 되는지 본다.
6. 설정 → AI 고르기에서 API 키를 붙여 넣는다.
7. 아이폰 키보드에 한국어(두벌식)와 영어가 있는지 확인한다.
8. **말하기 시작** → 마이크 켜기 → 전체 화면 공유.

## 주의
- 통화 중에는 알림을 포함한 화면 전체가 고른 AI 회사로 전송된다. 은행 앱은 끄고 쓴다.
- 멈추려면 "멈춰"라고 하거나 화면 공유를 끈다.
- 실제 아이폰에서 한글 입력은 아직 확인 전이다.

[Apache 2.0](LICENSE) · [출처](NOTICE) · [기여자](CREDITS.md). Apple, OpenAI, Anthropic, Google과 관계없는 개인 프로젝트.
