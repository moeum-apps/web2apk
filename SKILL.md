---
name: web2apk
description: >-
  웹앱을 안드로이드 APK로 변환하는 스킬. "APK로 만들어줘", "안드로이드 앱으로", "폰에 설치하게", "web2apk", "앱으로 포장해줘"를 언급하면 반드시 사용. Vite/React 빌드형 SPA와 순수 HTML 폴더 앱 모두 지원, Capacitor로 WebView 앱 포장. 재빌드/업데이트("APK 다시 뽑아줘", "버전 올려줘")에도.
---

# web2apk — 웹앱을 APK로

Capacitor로 웹앱을 안드로이드 APK로 포장한다. 결과물: 폰에 바로 설치 가능한 `앱명_vX.X.apk`.

## 0. 사전 확인 (코드 만지기 전에)

**환경 확인:**
```powershell
node --version                              # v18+
Test-Path "C:\Program Files\Eclipse Adoptium\jdk-21*"   # Capacitor 8+는 JDK 21 필수 (17은 빌드 실패: "invalid source release: 21")
Test-Path "$env:LOCALAPPDATA\Android\Sdk"   # True여야 함
```
- JDK 21이 없으면: `winget install EclipseAdoptium.Temurin.21.JDK --silent`. 전역 JAVA_HOME은 바꾸지 말 것 — §3에서 프로젝트별로 지정한다.
- ANDROID_HOME 환경변수는 비어 있어도 됨 — `android/local.properties`에 sdk.dir을 쓰는 방식으로 해결 (아래 3단계).
- Android SDK가 없으면 사용자에게 알리고 cmdline-tools 설치 절차 진행.

**앱 적합성 판정 (중요 — 부적합하면 빌드 전에 사용자에게 알린다):**
| 유형 | 판정 |
|---|---|
| 순수 프론트 (localStorage, 정적 HTML) | ✅ 최적 |
| 원격 백엔드 (Supabase, Firebase, 배포된 API) | ✅ 가능 — 인터넷 필요 |
| localhost/PC 사설 IP API 의존 (`127.0.0.1`, `192.168.x.x`) | ⚠️ PC 켜져 있어야만 동작하는 반쪽 앱 — 사용자에게 고지 후 진행 여부 확인 |
| Google OAuth 로그인 사용 | ⚠️ WebView에서 구글이 차단(`disallowed_useragent`)할 수 있음 — 고지 (해결책은 §7) |

## 1. 프로젝트 준비

**케이스 A — npm 프로젝트 (Vite/React 등):** 해당 프로젝트에서 진행.
```powershell
npm install @capacitor/core @capacitor/android
npm install -D @capacitor/cli
```

**케이스 B — 순수 HTML 폴더 (package.json 없음):** 래퍼 프로젝트를 만든다.
```powershell
mkdir <앱명>-apk; cd <앱명>-apk
npm init -y
npm install @capacitor/core @capacitor/android; npm install -D @capacitor/cli
mkdir www   # HTML/JS/CSS 파일을 www/로 복사 (index.html 필수)
```

## 2. Capacitor 설정

`capacitor.config.ts` (케이스 B는 `capacitor.config.json`) 직접 생성 — `npx cap init`은 대화형이라 파일을 직접 쓰는 게 확실하다:
```ts
import type { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  appId: 'com.moeum.<영문앱명>',   // 소문자·점 구분, 숫자로 시작 금지
  appName: '<한글 앱 이름>',          // 폰 홈화면에 표시될 이름
  webDir: 'dist',                    // Vite=dist, CRA=build, 케이스B=www
};

export default config;
```

```powershell
npm run build          # 케이스 A만 (webDir 채우기)
npx cap add android    # android/ 폴더 생성
```

## 3. SDK·JDK 경로 연결 (환경변수 안 건드리는 핵심)

```powershell
# properties 파일에서 백슬래시는 이스케이프 문자라서 슬래시로 바꿔 쓴다
$sdkPath = "$env:LOCALAPPDATA\Android\Sdk" -replace '\\','/'
Set-Content -Path android\local.properties -Value "sdk.dir=$sdkPath" -Encoding ascii

# JDK 21을 이 프로젝트 빌드에만 지정 (전역 JAVA_HOME이 17이어도 OK)
$jdk21 = (Get-ChildItem "C:\Program Files\Eclipse Adoptium" -Filter "jdk-21*" | Select-Object -First 1).FullName -replace '\\','/'
Add-Content -Path android\gradle.properties -Value "org.gradle.java.home=$jdk21"
```

## 4. APK 빌드

```powershell
npx cap sync android                          # 웹 자산 복사 (재빌드 때마다)
cd android
.\gradlew.bat assembleDebug --no-daemon       # 첫 빌드는 Gradle 다운로드로 5~10분
```
결과: `android\app\build\outputs\apk\debug\app-debug.apk`

빌드 후 반드시:
```powershell
Copy-Item android\app\build\outputs\apk\debug\app-debug.apk ..\<앱명>_v1.0.apk
```
APK를 프로젝트 루트에 버전명으로 복사하고, 사용자에게 보관 위치와 폰 전송 방법을 안내한다.

## 5. 폰 설치 안내 (사용자에게 이대로 전달)

1. APK 파일을 폰으로 전송 (카톡 나에게 보내기 / USB / 구글드라이브)
2. 폰에서 파일 탭 → "출처를 알 수 없는 앱 설치 허용" 확인 → 설치
3. 디버그 서명이라 "안전하지 않은 앱" 경고가 뜰 수 있음 — 개인 사용은 무시하고 설치 (플레이스토어 배포 시에만 release 서명 필요, §7)

## 6. 업데이트 / 재빌드

웹 코드 수정 후:
```powershell
npm run build; npx cap sync android
cd android; .\gradlew.bat assembleDebug --no-daemon
```
버전 표기 변경 시 `android/app/build.gradle`의 `versionCode`(정수 +1)와 `versionName`(예: "1.1") 수정. APK 파일명도 `앱명_v1.1.apk`로.

## 7. 자주 걸리는 문제

| 증상 | 해결 |
|---|---|
| `SDK location not found` | §3 local.properties 재확인 (이스케이프 포함) |
| `invalid source release: 21` | JDK 21 미설치 or gradle.properties의 org.gradle.java.home 누락 — §0, §3 재확인 |
| 라이선스 에러 | `& "$env:LOCALAPPDATA\Android\Sdk\cmdline-tools\latest\bin\sdkmanager.bat" --licenses` |
| Google OAuth가 WebView에서 차단됨 | `@capacitor/browser`로 시스템 브라우저에서 로그인 + 딥링크(`appId://callback`) 복귀 구성. 작업량 있음 — 사용자에게 필요 여부 먼저 확인 |
| 흰 화면 | 웹앱이 절대경로(`/assets/...`)를 쓰는지 확인 — Vite는 기본 OK. 콘솔 확인: `npx cap run android -l` 또는 chrome://inspect |
| 헤더/상단 UI가 상태바(시간·배터리)와 겹침, 위아래로 시스템바 밑까지 꽉 참 | Capacitor 8은 targetSdk 기본 36 → 안드로이드 15+에서 OS가 edge-to-edge를 강제해 웹뷰가 시스템바 밑까지 그림. `setStatusBarColor`는 targetSdk 35+에서 deprecated·무시라 소용없음. **해결 = `android/variables.gradle`의 `targetSdkVersion`을 34로 내림**(compileSdkVersion 36 유지 → 유효한 조합). OS가 강제 안 해서 웹뷰가 내용영역에만 그려짐 = 결정적·기기무관·플러그인 불필요. 이 버그는 브라우저엔 안 뜨고 실기기에서만 나타남. 대가 = 플레이스토어 출시 불가(스토어는 targetSdk 35+ 요구)지만 개인용이면 무관. 스토어 출시가 필요하면 대신 세이프에어리어 인셋 처리(`env(safe-area-inset-*)` + viewport-fit=cover, 또는 인셋 플러그인) 필요 |
| 앱 아이콘 바꾸고 싶다 | 1024x1024 PNG 1장 받아서 `npm i -D @capacitor/assets` → `npx capacitor-assets generate --android` |
| 플레이스토어 올리고 싶다 | keystore 생성 + `assembleRelease` + Play Console 등록 — 별도 작업 규모임을 고지. 제출 절차·심사 설문 답변 실례와 통신판매업 신고 요건은 따로 정리한다 |

## 고정 규칙

- appId는 한 번 정하면 바꾸지 않는다 (바꾸면 폰에서 별개 앱으로 설치됨).
- **내부 이름은 영문, 한글은 표시 이름(appName)에만.** 프로젝트 폴더명·Product명·번들 내부 식별자에 한글이 들어가면 유니코드 정규화(NFC/NFD) 차이로 스토어 서버의 서명 검증이 깨질 수 있다.
- android/ 폴더는 생성물이지만 커밋 대상 (네이티브 설정 포함). `local.properties`는 커밋 금지.
- 빌드 성공 여부는 APK 파일 존재로 확인하고, 파일 크기(대략 3~10MB+)도 함께 보고한다.
- 완성 후 결과물 경로와 버전을 작업 기록에 남긴다.
