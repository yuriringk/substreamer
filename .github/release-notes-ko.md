# Substreamer 한국어판 (8.1.9 기반)

원본 [ghenry22/substreamer](https://github.com/ghenry22/substreamer) 8.1.9를 포크해 한국어를 완전히 적용한 안드로이드 빌드입니다. (GPL-3.0-or-later, 소스는 이 저장소에 그대로 공개)

## 포함 변경
- 한국어 번역 `src/i18n/locales/ko.json`을 영어 원문 기준 **1,163/1,163 키 전체**로 교체
- 설정 → 언어 목록에 **한국어** 추가
- 휴대폰 시스템 언어가 `ko-KR`이면 앱이 자동으로 한국어로 시작
- 숫자·날짜·복수형 포맷용 한국어(ko) Intl 로케일 데이터 로드 추가
- **구조화 가사(싱크 가사) 지원 (`v8.1.9-ko.2`)** — `serverCapabilityService`가 OpenSubsonic 확장 `songLyrics`를 보고 `structuredLyrics`를 허용하도록 패치했습니다. 서버 `type`을 알지 못하는 자체 호스팅 OpenSubsonic 서버(예: `telegram-music-pwa`)에서도 `getLyricsBySongId`의 줄별 싱크 가사가 표시됩니다(예전에는 항상 클래식 `getLyrics` 평문으로 폴백).
- 오프라인 다운로드 기본값(`mp3`·320k)은 그대로 유지합니다 — 서버 `telegram-music-pwa v2.3.7+`가 `format=mp3` 요청에 진짜 MP3(`audio/mpeg`)를 돌려주도록 맞춰져 확장자와 내용이 일치합니다.

## APK 정보
- 파일: `substreamer-8.1.9-ko.apk` (파일명은 `app.json`의 버전을 따르므로, 태그에 `-ko.2` 같은 접미사가 붙어도 파일명은 그대로입니다)
- 릴리스 빌드(JS 번들 내장, Metro 서버 없이 단독 실행)
- 서명: GitHub Actions Secrets에 보관한 전용 릴리스 키스토어(JKS)로 서명한 사이드로드용 빌드(Play 스토어 배포용 아님). 같은 키로 서명한 다음 빌드는 기존 앱 위에 덮어쓰기 설치할 수 있습니다.
- 패키지 이름: `com.ghenry22.substream2` (원본과 동일)
- 지원: Android 10(API 29) 이상, ABI arm64-v8a / armeabi-v7a / x86 / x86_64 포함

## 설치 전 꼭 확인
- Play 스토어에서 설치한 Substreamer가 이미 있다면 **서명 키가 달라 덮어쓰기가 되지 않습니다.** 먼저 기존 Substreamer 앱을 삭제(제거)한 뒤 이 APK를 설치하세요.
- 첫 배포본(`v8.1.9-ko.1`)은 디버그 키로 서명했으므로 그 버전이 설치돼 있다면 역시 삭제 후 설치해야 합니다. 이 릴리스부터는 전용 릴리스 키로 서명하므로 이후 업데이트는 덮어쓰기로 설치됩니다.
- 앱을 삭제하면 기기에 저장해 둔 오프라인 음원·설정도 함께 지워집니다. 서버 주소와 계정 정보를 미리 확인해 두세요.
- 브라우저에서 APK를 내려받은 경우 "출처를 알 수 없는 앱 설치"를 한 번 허용해야 할 수 있습니다.
