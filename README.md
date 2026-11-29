# 호카이 앱

영어 학원 주간 단어시험을 게임처럼 대비하는 앱이에요.

- **웹앱:** GitHub Pages 주소를 열고 홈 화면에 추가해서 설치해요. 아이폰과 안드로이드 모두 돼요.
- **안드로이드 APK:** GitHub Actions가 자동으로 만든 설치 파일을 받아서 설치해요.

---

## 아이 휴대폰에 설치하기

### 안드로이드: APK로 설치 (진짜 앱처럼 설치돼요)

1. 휴대폰에서 아래 주소를 열어요. 카톡으로 보내 두면 편해요.
   `https://github.com/pdroyals/hokai/releases/latest/download/hokai.apk`
2. 다운로드가 끝나면 **hokai.apk**를 눌러요.
3. 처음이면 "이 출처의 앱 설치 허용" 화면이 나와요. Chrome이나 카카오톡에 대해 **허용**을 켜요.
4. **설치**를 눌러요. Play 프로텍트 경고가 나오면 **무시하고 설치**를 눌러요. Play 스토어 심사를 안 거친 앱이라 나오는 안내예요.
5. 홈 화면에 생긴 **호카이** 아이콘으로 열어요.

**업데이트할 때**는 같은 주소에서 새 APK를 받아 위와 똑같이 설치해요. 진도와 단어장은 그대로 남아요.

### 안드로이드·아이폰: 웹앱으로 설치

1. `https://pdroyals.github.io/hokai/` 주소를 열어요.
   - 안드로이드는 Chrome으로 열어요.
   - 아이폰은 반드시 Safari로 열어요.
2. 설치해요.
   - **안드로이드:** 메뉴(⋮) → **앱 설치** (또는 **홈 화면에 추가**)
   - **아이폰:** 공유 버튼 → **홈 화면에 추가**

웹앱은 주소에 새 버전이 올라가면 앱을 다시 열 때 자동으로 업데이트돼요.

---

## GitHub로 배포하는 원리

```
index.html 등 웹앱 파일 ──push──▶ GitHub 저장소 (main 브랜치)
                                   │
                ┌──────────────────┴──────────────────┐
                ▼                                     ▼
          GitHub Pages                         GitHub Actions
   저장소 파일을 그대로 웹사이트로 공개        (.github/workflows/android.yml)
   https://pdroyals.github.io/hokai/            Capacitor로 웹앱을 안드로이드 앱으로 감싸
   → 웹앱 설치 주소                             APK를 빌드·서명해서 Releases에 올림
                                              → APK 설치 주소
```

- **GitHub Pages**는 저장소에 있는 파일을 그대로 무료 웹사이트로 띄워 줘요. https 주소가 생기고, 웹앱이 홈 화면 설치와 오프라인 사용을 지원해서 바로 설치할 수 있어요.
- **GitHub Actions**는 push할 때마다 GitHub 서버가 이 작업을 대신 해요.
  1. 웹앱 파일을 Capacitor(웹앱을 안드로이드 앱으로 감싸는 도구)로 감싸요.
  2. 안드로이드 SDK로 APK를 빌드해요.
  3. 저장해 둔 서명 키로 서명해요.
  4. **Releases**에 `v1.번호`로 올려요.
  - `releases/latest/download/hokai.apk` 주소는 항상 가장 최근 APK를 가리켜요.
- **서명 키가 중요한 이유:** 안드로이드는 처음 설치한 앱과 같은 키로 서명된 APK만 업데이트로 받아줘요. 그래서 키를 저장소 **Secrets**에 한 번 넣어 두고 매번 같은 키로 서명해요. 키를 잃어버리면 앱을 지우고 다시 깔아야 해서 진도가 사라져요. 받은 키 파일은 안전한 곳에 꼭 따로 보관하세요.

---

## 처음 한 번 하는 설정

### 1) 저장소 만들기

GitHub → **New repository** → 이름 `hokai` → **Public** → Create로 만들어요. 이 폴더의 파일을 전부 올려요.

```bash
git init -b main
git add .
git commit -m "호카이 앱"
git remote add origin https://github.com/pdroyals/hokai.git
git push -u origin main
```

### 2) GitHub Pages 켜기

저장소 → **Settings → Pages**로 가요.

- Source: **Deploy from a branch**
- Branch: `main` / `/(root)` → **Save**

1~2분 뒤에 `https://pdroyals.github.io/hokai/`가 열려요.

### 3) APK 서명 키 넣기

저장소 → **Settings → Secrets and variables → Actions → New repository secret**에서 두 개를 만들어요.

| 이름 | 값 |
|---|---|
| `ANDROID_KEYSTORE_B64` | 서명 키 파일(`hokai-release.jks`)을 base64로 바꾼 글자 |
| `ANDROID_KEYSTORE_PASS` | 키 비밀번호 |

키 파일을 base64로 바꾸는 방법이에요.

- **윈도우 PowerShell:**
  ```powershell
  [Convert]::ToBase64String([IO.File]::ReadAllBytes("hokai-release.jks")) | Set-Clipboard
  ```
- **맥/리눅스:**
  ```bash
  base64 -w0 hokai-release.jks
  ```

새 키를 직접 만들 때는 아래 명령을 써요.

```bash
keytool -genkeypair -keystore hokai-release.jks -alias hokai -keyalg RSA -keysize 2048 -validity 10000
```

secret이 없으면 Actions가 디버그 APK를 대신 만들어요. 디버그 APK는 설치는 되지만, 빌드할 때마다 키가 달라져서 업데이트할 때 앱을 지웠다 다시 깔아야 해요.

### 4) APK 만들기

- **Actions** 탭 → **안드로이드 APK 만들기** → **Run workflow**를 눌러요.
- 그다음부터는 `main`에 push할 때마다 자동으로 만들어져요.
- 약 5분 뒤에 **Releases**에 `hokai.apk`가 올라와요.

---

## 앱 고치고 다시 배포하기

1. `index.html`을 고쳐요.
2. `git add . && git commit -m "고친 내용" && git push` 해요.
3. 그러면 두 곳이 같이 바뀌어요.
   - **웹앱:** 1~2분 뒤 자동으로 바뀌어요.
   - **APK:** 약 5분 뒤 새 버전이 Releases에 올라와요. 휴대폰에서 같은 주소로 받아 덮어 설치하면 돼요.

## 알아둘 점

- **사진으로 단어 읽기:** 앱의 **부모 설정**에 Claude API 키(console.anthropic.com)를 넣어야 써요. 키는 그 휴대폰에만 저장되고, 사용한 만큼 요금이 나와요.
- **휴대폰마다 따로 저장:** 진도, 프로필, 단어장은 휴대폰마다 따로 저장돼요. 다른 휴대폰으로 옮길 때는 부모 설정의 **공유 코드**나 **백업**을 써요.
- **영어 발음:** 안드로이드 앱의 발음은 휴대폰 음성 엔진을 써요. 한국식으로 들리면 설정 → 텍스트 음성 변환 → Google 음성 엔진에서 영어(미국) 음성을 받아요.
- **아이폰:** 앱스토어 밖에서 설치 파일을 깔 수 없어요. 웹앱(홈 화면에 추가)으로 써요.
