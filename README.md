# 알지톡 iOS — algetalk-ios

소원 녹음·확언 앱 **알지톡**의 iOS 앱 프로젝트입니다.
웹앱(`web/`)을 [Capacitor 9](https://capacitorjs.com/)로 감싼 형태이며,
번들 ID는 `com.museedle.algetalk`, 현재 버전은 **0.14.0 (빌드 18)** 입니다.

- 소원을 내 목소리로 녹음하고, 확언 문장을 반복 재생합니다.
- 배경음(빗소리·파도·우주) 반복 재생, 소원클럽(공유 소원 보기)이 포함됩니다.
- 소원클럽 신고/차단 기능은 앱에 없습니다. 소원클럽 콘텐츠 관리는 관리자 페이지에서 숨기기·삭제로만 가능합니다.

> **버전 불일치 안내:** 이 리포지토리는 **0.14.0**을 사용합니다.
> 공개된 스크린샷에 앱 버전이 **2.0.0**으로 찍혀 있지만, 소스 코드와 Android APK는 0.14.0입니다.
> 스크린샷의 2.0.0은 소스와 맞지 않는 표기이므로, 이 리포는 소스 기준인 0.11.0을 따릅니다.

## 요구 사항

| 항목 | 버전 |
| --- | --- |
| Xcode | 16 이상 (macOS에서만 가능) |
| iOS 배포 대상 | 16.0 이상 |
| Swift | 5.0 |
| Node.js | 22 (CI도 22 사용) |
| Capacitor | 9.1.0 |

## 구조

```
algetalk-ios/
├── web/                  # 웹앱 원본 (이것을 고치고 npm run sync로 반영)
├── mobile/
│   ├── capacitor.config.json   # appId com.museedle.algetalk, webDir www
│   ├── package.json            # 0.11.0, Capacitor 9
│   ├── scripts/copy-web.mjs    # web/ → www/ 복사 (admin/prototype/spec 제외)
│   ├── www/                    # 동기화된 웹 (빌드 가능한 상태 유지용으로 포함)
│   └── ios/
│       └── App/
│           ├── App.xcodeproj/             # 타겟 App, 공유 스킴 App 포함
│           ├── App/                       # Swift 소스, Info.plist, Assets
│           └── CapApp-SPM/Package.swift   # Capacitor SPM 의존성
├── HANDOFF/              # 설계·빌드 인수인계 문서 (참고용)
└── .github/workflows/ios.yml   # CI: 서명 없는 아카이브 빌드
```

`mobile/ios/App/App/public`, `mobile/ios/App/App/capacitor.config.json`,
`mobile/ios/App/App/config.xml`은 `cap sync`가 생성하는 파일이라 리포에 넣지 않습니다
(`.gitignore` 참조). 클론 후 `npm run sync`로 다시 생성됩니다.

## 로컬 빌드 (Mac + Xcode)

```bash
cd mobile
npm ci
npm run sync        # web/ → www/ 복사 후 iOS 프로젝트에 반영 (웹을 고칠 때마다)
npm run ios         # Xcode 열기
```

Xcode에서:

1. 프로젝트(App) → **Signing & Capabilities**에서 본인의 **Team**을 선택합니다.
2. 실행 대상을 실제 아이폰 또는 시뮬레이터로 고르고 **Run(▶)** 합니다.

웹만 고쳤을 때는 Xcode를 다시 열 필요 없이 `npm run sync` 후 다시 Run 하면 됩니다.

## CI 빌드 (GitHub Actions)

`.github/workflows/ios.yml`이 `macos-latest` 러너에서 실행됩니다.

1. Checkout → Node.js 22 설정
2. `cd mobile && npm ci`
3. `npm run sync`
4. `xcodebuild -project ios/App/App.xcodeproj -scheme App -destination 'generic/platform=iOS' -configuration Release CODE_SIGNING_ALLOWED=NO archive -archivePath build/App.xcarchive`
5. `build/App.xcarchive`를 아티팩트로 업로드

이 CI 결과물은 **서명 없는 아카이브**입니다. 그대로는 아이폰에 설치되지 않으며,
빌드가 깨지지 않는지 확인하는 용도입니다.

## 서명과 Apple Developer Program 가입

실제 아이폰 설치·TestFlight·App Store 제출에는 서명이 필요하고,
서명에는 **Apple Developer Program 멤버십(연 ₩129,000)이 필요**합니다.

**현재 상태: 아직 미가입입니다.** 그래서 이 리포만으로는 서명된 빌드·제출이 불가능하고,
목표는 Xcode에서 빌드 가능한 프로젝트 완성까지입니다.

가입 후 서명하는 방법:

1. [Apple Developer](https://developer.apple.com/programs/)에서 Program에 가입·결제합니다.
2. Xcode → Settings → Accounts에 Apple ID를 추가합니다.
3. 프로젝트 → Signing & Capabilities에서 Team을 선택하면 Xcode가
   자동으로 프로비저닝 프로파일을 만듭니다 (CODE_SIGN_STYLE Automatic).
4. Product → Archive → Distribute App → TestFlight / App Store 순으로 제출합니다.

### CI에서 서명된 아카이브 만들기 (가입 후)

GitHub Secrets에 인증서와 프로비저닝 프로파일을 넣는 방식입니다.
`ios.yml`의 `CODE_SIGNING_ALLOWED=NO` 아카이브 단계를 서명 단계로 바꾸고,
다음 Secrets를 등록한 뒤 워크플로에서 가져와 키체인에 넣습니다.

| Secret | 내용 |
| --- | --- |
| `IOS_CERTIFICATE_P12` | 배포용 인증서(.p12)를 base64로 인코딩한 값 |
| `IOS_CERTIFICATE_PASSWORD` | .p12 비밀번호 |
| `IOS_PROVISIONING_PROFILE` | 배포용 프로비저닝 프로파일(.mobileprovision)을 base64로 인코딩한 값 |
| `IOS_KEYCHAIN_PASSWORD` | 임시 키체인 비밀번호 |

인증서·프로파일·비밀번호는 절대 리포지토리에 커밋하지 않습니다.
자세한 절차는 Apple 공식 문서의 "Distributing your app"과
`fastlane match` 문서를 참고하세요.

## 권한

`mobile/ios/App/App/Info.plist`에 선언된 권한은 아래 두 가지뿐입니다.

| 키 | 용도 |
| --- | --- |
| `NSMicrophoneUsageDescription` | 소원 문장을 내 목소리로 녹음할 때 마이크 사용. 문구: "소원 문장을 내 목소리로 녹음하려면 마이크가 필요해요." |
| `UIBackgroundModes` → `audio` | 백그라운드 사운드 재생용. 앱이 백그라운드에 있어도 오디오 세션이 유지되도록 선언합니다. |

그 외 권한 키는 추가하지 않았습니다. 카메라, 위치, 알림 등은 사용하지 않습니다.

### Android → iOS 권한 변환 내역

| Android (AndroidManifest) | iOS 대응 |
| --- | --- |
| `RECORD_AUDIO` | `NSMicrophoneUsageDescription` (마이크 사용 목적 문구) |
| `INTERNET` | iOS는 별도 plist 키가 불필요 (네트워크 사용에 권한 선언이 없음) |
| `MODIFY_AUDIO_SETTINGS` | iOS 대응 없음. 오디오 세션 설정은 코드에서 `AVAudioSession`으로 처리 |

## 백그라운드 재생 — 아직 미구현 (중요)

포그라운드에서는 소원·확언·배경음 재생이 동작하지만,
**화면이 꺼진 백그라운드에서 소리를 이어 재생하는 네이티브 플러그인은 아직 구현되지 않았습니다.**
`UIBackgroundModes`의 `audio` 선언은 그 전제 조건일 뿐, 이것만으로는 백그라운드 재생이 완성되지 않습니다.

구현이 필요한 내용(HANDOFF `05-build-and-release.md` E절):
iOS는 `AVAudioSession` `.playback` + `AVAudioPlayer` 루프,
Android는 포그라운드 서비스(`mediaPlayback`) + MediaSession을
Capacitor 커스텀 플러그인 하나(`start(wishId, fileUrl, volume)`, `stop()`, `onTick` 이벤트)로 묶는 작업입니다.
'하루 10,800번'처럼 화면이 꺼진 동안에도 8초마다 재생되는 동작은 이 플러그인이 있어야 성립합니다.

## 검증 상태

- ✅ `npm run sync` (copy-web + cap sync) — 이 Linux VM에서 실행해 성공했습니다.
  `ios/App/App/public`이 `mobile/www`와 일치함을 `diff`로 확인했습니다
  (Capacitor가 추가하는 `cordova.js`, `cordova_plugins.js` 제외).
- ✅ 버전: `package.json`·`package-lock.json`·`project.pbxproj`(Debug/Release) 모두 0.11.0, 빌드 3.
- ✅ 공유 스킴 `App.xcscheme` 포함 (빌드·실행·테스트·프로파일·아카이브).
- ❌ **Xcode 빌드는 검증하지 못했습니다.** 이 VM은 Linux라 Xcode가 없어서
  `xcodebuild` 실행, 시뮬레이터 실행, 아카이브 생성이 불가능합니다.
  첫 Xcode 빌드는 Mac에서 직접 확인해야 하며, CI(`ios.yml`)가 그 첫 검증 수단입니다.
- ❌ 백그라운드 재생 네이티브 플러그인 미구현 (위 절 참조).
- ❌ Apple Developer Program 미가입으로 서명·TestFlight·제출 불가 (위 절 참조).

## 참고 문서

- `HANDOFF/05-build-and-release.md` — 빌드·서명·배포 안내 원본
- `HANDOFF/02-architecture.md`, `HANDOFF/04-server-api.md` — 구조와 서버 API
- 서버 주소: `https://aladintalk.com/algetalk` (공개 서버 주소, `web/config.js` 참조)
