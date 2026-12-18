# web2apk

웹앱을 안드로이드 APK로 포장하는 Claude 스킬입니다. Vite/React 같은 빌드형 SPA와 순수 HTML 폴더 앱을 Capacitor WebView 앱으로 만들고, 폰에 바로 설치할 수 있는 `앱명_vX.X.apk`까지 뽑습니다.

## 하는 일

- 빌드형 SPA(Vite/React)와 순수 HTML 폴더 앱 모두 지원
- Capacitor Android 프로젝트 생성과 SDK·JDK 경로 연결
- APK 빌드와 재빌드(버전 올리기)
- WebView에서 자주 막히는 문제 해결 표: JDK 21 요구, SDK 경로, Google OAuth 차단, edge-to-edge 시스템바 겹침, 앱 아이콘 변경 등

## 설치

```bash
git clone https://github.com/moeum-apps/web2apk.git ~/.claude/skills/web2apk
```

Windows PowerShell:

```powershell
git clone https://github.com/moeum-apps/web2apk.git "$env:USERPROFILE\.claude\skills\web2apk"
```

## 사용

Claude에서 "이 웹앱 APK로 만들어줘", "안드로이드 앱으로", "앱으로 포장해줘"처럼 말하면 됩니다. 전체 절차와 판정 기준은 [SKILL.md](SKILL.md)에 있습니다.

## 필요한 환경

- Node.js 18+
- JDK 21 (Capacitor 8+)
- Android SDK

## 참고

- 폰에 직접 설치하는 디버그 APK 흐름입니다. 플레이스토어 출시는 서명·콘솔 심사 절차가 별도로 필요합니다.
