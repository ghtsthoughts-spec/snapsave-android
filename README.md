# SnapSave Android — X · 인스타 · 스레드 초경량 미디어 저장 앱

갤럭시 등 안드로이드 앱에서 **공유 버튼 → `SnapSave로 저장`** 한 번으로 사진·영상·GIF를 갤러리에 바로 저장하는 무료 네이티브 앱입니다. (서버비 **영구 0원**)

## 공식 페이지
- **공식 안내 페이지:** https://ghtsthoughts-spec.github.io/snapsave-android/
- **최신 APK 다운로드 (Releases):** https://github.com/ghtsthoughts-spec/snapsave-android/releases/latest
- **개인정보처리방침 (Privacy Policy):** https://ghtsthoughts-spec.github.io/snapsave-android/privacy.html
- **개발자 응원하기 (Support):** https://ghtsthoughts-spec.github.io/snapsave-android/support.html

## 주요 기능
- **안드로이드 공유 시트 연동:** X · 인스타그램 · 스레드 앱에서 공유 버튼 → **`SnapSave로 저장`**
- **자동 저장 모드:** `[공유 시 바로 자동 저장]` 스위치를 켜두면 1개짜리 미디어는 공유 즉시 갤러리에 저장
- **클립보드 자동 감지:** 링크를 복사한 뒤 앱을 열면 상단에 불러오기 배너 표시
- **갤러리 자동 분류:**
  - 사진: `Pictures/SnapSave/X`, `Instagram`, `Threads`
  - 영상/GIF: `Movies/SnapSave/X`, `Instagram`, `Threads`
- **화질 선택 & 여러 장 저장:** 다중 비트레이트 영상 화질 선택 칩 및 `[전체 저장]` 지원
- **앱 내 업데이트 확인:** GitHub Releases 최신 버전 확인 지원

> **참고:** 유튜브 다운로드 기능은 정책/유지보수 관점에서 제외했으며, 공개 게시물 기준으로 동작합니다.

---

## 1. APK 설치하기 (Android)
1. [GitHub Releases](https://github.com/ghtsthoughts-spec/snapsave-android/releases/latest)에서 최신 `SnapSave-v1.0.2.apk`를 내려받습니다.
2. APK 파일을 눌러 설치합니다. (처음 설치 시 *"알 수 없는 앱 설치 허용"*을 1회 켜주세요.)
3. X · 인스타그램 · 스레드 앱에서 게시물의 **공유** → **`SnapSave로 저장`**을 선택하면 바로 저장됩니다!

---

## 2. GitHub Releases 자동 배포 방법 (무료)

이 프로젝트에는 `.github/workflows/release-apk.yml` 워크플로우가 포함되어 있어, **태그만 푸시하면 GitHub 서버가 자동으로 테스트 → APK 빌드 → Releases 등록**까지 완료합니다.

```powershell
git tag v1.0.1
git push origin v1.0.1
```

### (선택) 정식 서명 키스토어 등록
Secrets를 등록하지 않아도 기본 디버그 서명으로 설치 가능한 APK가 자동 빌드됩니다.  
향후 **기존 앱 위에 덮어쓰기 업데이트**가 안정적으로 되게 하려면 GitHub 저장소 `Settings → Secrets and variables → Actions`에 아래 4개를 등록하세요:
- `KEYSTORE_BASE64` (`release.jks`를 base64 인코딩한 문자열)
- `KEYSTORE_PASSWORD`
- `KEY_ALIAS`
- `KEY_PASSWORD`

---

## 3. 로컬 빌드 (Windows `E:\` SSD 기준)
```powershell
$env:JAVA_HOME = "E:\Antigravity\tools\jdk-17"
$env:ANDROID_HOME = "E:\Antigravity\tools\android-sdk"
$env:GRADLE_USER_HOME = "E:\Antigravity\caches\gradle"
.\gradlew.bat testDebugUnitTest
.\gradlew.bat assembleRelease
```
