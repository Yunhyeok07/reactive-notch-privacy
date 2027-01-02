# 리액티브 노치

[English](README.md) · **한국어**

**태블릿**의 카메라 노치를 살아 있는 섬으로 바꾸는 안드로이드 앱입니다. 갤럭시 탭 S9 Ultra를 기준으로 만들었고, 안드로이드 12 이상의 다른 태블릿에서도 쓸 수 있습니다. 노치가 없는 태블릿에서는 위쪽 가운데에 작은 섬이 뜹니다.

### [APK 내려받기](https://github.com/Yunhyeok07/reactive-notch-app/releases/latest) · [소개 영상 보기](media/reactive-notch.mp4)

[![움직이는 리액티브 노치](media/preview.gif)](media/reactive-notch.mp4)

> **아직 시험 중인 버전입니다.** 가로 모드에서만 동작하고, 휴대전화는 지원하지 않습니다.

## 할 수 있는 일

- **오늘**: 날짜와 날씨, 다음 일정, 할 일. 지구본에서 원하는 곳을 골라 예보를 봅니다.
- **음악**: 노치 옆에 앨범 그림과 파형이 나오고, 재생과 음량을 조절합니다.
- **타이머, 노트, 일정과 할 일**: 타이머는 화면이 꺼져도 제때 끝납니다.
- **클립보드**: Ctrl + C로 복사한 글과 캡처를 7일 동안 모아 둡니다.
- **캡처와 글자 읽기**: Shift + Alt + S로 화면의 일부를 복사하고, Shift + Alt + T로 글자를 뽑습니다.
- **파일 보관함**: 파일을 노치에 놓아 두었다가 다른 앱으로 끌어다 놓습니다.
- **LocalSend**: [LocalSend](https://localsend.org)를 쓰는 컴퓨터, 휴대전화와 와이파이로 파일을 주고받습니다.
- **이어폰**: 배터리와 음량. 일부 소니와 갤럭시 버즈의 노이즈 캔슬 조작은 실험 기능이고, 기본은 꺼져 있습니다.
- **AI(선택)**: 내 Gemini API 키를 넣으면 노트 찾기와 고치기, 타이머, 앱 설정 바꾸기를 말로 시킬 수 있습니다.

한국어, 영어, 중국어(간체), 일본어, 스페인어를 지원합니다.

![날씨, 클립보드, 파일 보관함, 타이머, 이어폰, AI 페이지](media/screens-ko.png)

## 설치

1. 태블릿에서 [Releases](https://github.com/Yunhyeok07/reactive-notch-app/releases/latest)의 `ReactiveNotch-….apk`를 받아 엽니다. 물어보면 브라우저의 앱 설치를 허용합니다.
2. 앱을 열고 권한 안내를 따릅니다. 접근성 서비스는 섬을 그리고 단축키를 알아채는 데 쓰고, 켜기 전에 무엇을 읽는지 알려 줍니다.
3. 접근성 스위치가 회색이면 **앱 정보 → ⋮ → 제한된 설정 허용**을 누르고 다시 시도합니다.

새 버전은 그대로 덮어 설치하면 되고, 앱의 내용은 남습니다.

## AI 쓰기

키를 넣기 전에는 꺼져 있습니다. [Google AI Studio](https://aistudio.google.com/apikey)에서 키를 만들어 AI 페이지에 붙여넣으세요.

- 물은 말, 답하는 데 필요한 앱의 내용, 공유를 켠 화면이 Google로 갑니다.
- 무료 키로 보낸 내용은 Google이 제품을 개선하는 데 쓰고 사람이 볼 수 있으니, 민감한 내용은 묻지 마세요.
- 만 18세부터 쓸 수 있습니다. [Google의 약관](https://ai.google.dev/gemini-api/terms)이 적용되며, 유럽경제지역, 스위스, 영국의 이용자에게 제공하는 앱은 유료 서비스만 쓰게 하는 조건도 들어 있습니다.

## 개인정보

회원 가입, 광고, 추적이 없고 개발자가 운영하는 서버도 없습니다. [개인정보처리방침](privacy/ko.md)을 읽어 보세요.

## 의견 보내기

태블릿 모델, 안드로이드 버전, 생긴 일을 [이슈](https://github.com/Yunhyeok07/reactive-notch-app/issues)에 적거나 yunhyeook@gmail.com으로 보내 주세요. 이슈는 누구나 볼 수 있으니 개인 정보는 적지 마세요.

## 만든 재료

날씨 자료는 [MET Norway](https://api.met.no/)([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))의 것을 앱이 간추려 보여 줍니다. 파일 주고받기는 [LocalSend](https://github.com/localsend/localsend)의 코어(Apache 2.0)를 씁니다. 지도 자료는 [Natural Earth](https://www.naturalearthdata.com/)와 [GeoNames](https://www.geonames.org/)(CC BY 4.0), 글꼴은 IBM Plex Sans KR(OFL 1.1)입니다. Google, 삼성, 소니, LocalSend가 만들거나 보증하는 앱이 아닙니다.

이 저장소에는 앱과 소개, 개인정보처리방침만 있고 소스 코드는 없습니다.
