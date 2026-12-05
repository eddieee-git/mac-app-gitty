> 문서·UI 규칙은 ../mac-app/STYLE.md를 따른다. 다르게 할 때는 여기에 이유를 적는다.

# Gitty 개발 메모

Git 저장소를 파일 관리자처럼 다루는 macOS 앱. Swift Package 실행 파일 하나로, Xcode 없이 Command Line Tools만으로 빌드한다.
macOS 14 이상, Apple 실리콘과 Intel. 저장소: `eddieee-git/mac-app-gitty` (공개). 번들 ID `com.eddieee.Gitty`.
구조는 [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## 지켜야 할 것

- **Apple 계정이 필요한 기능은 만들지 않는다.** 공증, Developer ID 서명 등.
- 사용자 문구는 한국어로 쓰고 `tr("…")`로 감싼다. 영어는 `Resources/en.json`. 말투는 "~해요".
- 문서는 README·CHANGELOG 한/영 두 벌.
- **스크린샷에 개인 내용(저장소·파일 이름)이 나오지 않게 한다.**

## STYLE.md와 다른 점

- Dock 앱이라 메뉴바 메뉴 대신 앱 메뉴(Gitty → 업데이트 확인…)와 창 위 알림 띠를 쓴다.
- 로그인 시 실행은 없다(창을 여는 앱이라 맞지 않음).
- 문구 함수는 `L(…)`가 아니라 `tr(…)`다. 끼워 넣는 값을 문자열 보간으로 쓰는 방식이라 그대로 둔다.
- Intel Mac도 지원한다(universal 빌드).

## 명령

```bash
./scripts/test.sh           # 동작 시험 (로컬 bare 저장소로, GitHub에 아무것도 안 보냄)
./scripts/build-app.sh      # build/Gitty.app + build/Gitty-<버전>.dmg
./scripts/release.sh        # 태그를 달고 GitHub 릴리스에 dmg와 서명(.sig) 첨부
./scripts/make-icon.sh      # 앱 아이콘 다시 그리기 (Resources/AppIcon.icns, docs/images/icon.png)
python3 scripts/l10n.py     # 번역 빠진 문구 찾기
```

## 업데이트

- 업데이트 코드는 다섯 앱 공통 `Sources/Gitty/AppUpdater.swift`다. **여기서 고치지 않는다.** 원본은 `../mac-app/shared/AppUpdater.swift`이고
  `../mac-app/scripts/sync-shared.sh`로 복사한다. Gitty에만 해당하는 값은 `UpdaterSetup.swift`에 있다.
- 공개 키는 `Resources/Info.plist`의 `GittyUpdatePublicKey`, 비밀 키는 릴리스하는 Mac의 로그인 키체인("Gitty Update Signing")에만 있다.
  서명 파일이 없거나 맞지 않는 릴리스는 설치하지 않는다.

```bash
swift scripts/update-signing.swift public-key   # 키체인의 키로 공개 키 확인
swift scripts/update-signing.swift keygen       # 새 키 만들기 (처음 한 번)
swift scripts/update-signing.swift export ~/Desktop/gitty-key.txt   # 백업 (비밀번호 관리자에 옮기고 파일은 지우기)
swift scripts/update-signing.swift import ~/Desktop/gitty-key.txt   # 다른 Mac에서 릴리스할 때 키체인에 넣기
```

비밀 키를 잃어버리면 새 키를 넣은 버전을 사용자가 한 번 직접 설치해야 한다. 꼭 백업해 둔다.

## 릴리스 순서

1. `Resources/Info.plist`의 `CFBundleShortVersionString`(그리고 `CFBundleVersion`)을 올린다.
2. `docs/releases/v<버전>.md`에 릴리스 노트를 쓴다(설치와 업데이트 → 새 기능 → 바뀐 점 → 고친 점 → 알려진 제한 → `## English`).
3. `CHANGELOG.md`와 `CHANGELOG.en.md` 맨 위에 그 버전을 더한다.
4. `./scripts/test.sh` → `./scripts/release.sh`.

## 지금 상태 (2026-12-06)

- **작업 Mac**: 2026-12-06부터 **이 Mac 한 대에서만** 작업한다(macOS 26.6.2, Apple 실리콘). 처음 작업한 Mac은 지운다.
  이 Mac에서 확인한 것: Command Line Tools(Swift 6.3.3), `gh` 로그인(eddieee-git), `git-lfs`, 키체인 "Gitty Update Signing"의 공개 키가
  `GittyUpdatePublicKey`와 같고 시험 서명→검증 통과, `./scripts/test.sh` 통과, `./scripts/build-app.sh`로 universal 앱·dmg 만들어짐.
  이 Mac에는 Google Drive가 없다. `/Applications/Gitty.app`은 0.2.4(아래 업데이트 확인으로 설치됨).
  git 작성자는 전역 설정(`eddieee-git`, GitHub noreply 주소)으로 맞췄다.
- `test.sh`의 "검색어가 바뀌면 바로 멈춤"(`/`를 훑다 0.1초 뒤 취소, 1초 안에 끝나야 함)은 새 Mac 첫 실행에서 한 번 실패하고 다시 돌리면 통과했다.
  디스크를 처음 훑을 때 폴더 하나 읽는 데 오래 걸린 것으로 보인다. 또 실패하면 다시 돌린다.
- GitHub 최신 릴리스는 **v0.2.4** (2026-12-06, 이 Mac에서 냄). 코드도 0.2.4이고 `main`에 릴리스하지 않은 변경은 없다. 다음에 낼 버전은 **0.2.5**.
- 0.2.4에 들어간 것: 공통 파일만 — 설정 → 정보의 다른 앱 목록을 Epp · Mdy로, 업데이트 확인 404를 쉬운 문구로.
  (0.2.3 뒤 `mac-app`에서 복사해 온 변경인데 릴리스가 안 돼 있었다. 공통 파일을 복사해 오면 릴리스할지 같이 본다.)
- 0.2.3에 들어간 것: 더블클릭으로 주고받기(처음 한 번 묻기, 설정에서 열기로), Git 휴지통, 새 저장소 만들기, 브랜치 고르기, 저장소 용량 표시·경고,
  커밋 메시지 직접 쓰기(설정, 기본 끔), 다시 켜면 탭마다 지난 저장소·폴더 열기, 작업 끝 알림, 작업 줄 세우기, 내 폴더 쪽 되돌리기,
  쉬운 오류·오프라인 처리, 업데이트 자동 설치 기본 켬, 파일 내용 비밀 검사, 공개 전환 감지, 커밋 직전 취소 되돌림, 속도 개선.
- 릴리스 흐름: 0.1.0 → 0.1.1(드롭 업로드 수정, 탐색기 화면) → 0.1.2(자동 업데이트·서명, 되돌리기, 변경 기록) → 0.1.3(충돌 정리, 미리 보기) →
  0.1.4~0.1.6(Google Drive 내 드라이브) → 0.2.0(탭, 폴더 맞추기, 안전 경고, 취소, 영어 화면 등) → 0.2.1(업데이트 403) → 0.2.2(공통 AppUpdater, 문서 공통 틀) →
  0.2.3(더블클릭 복사, 휴지통, 브랜치, 새 저장소, 용량, 되돌리기 확대, 비밀 내용 검사 등) → 0.2.4(다른 앱 목록).
- 확인한 것: `scripts/test.sh` 전부 통과, GitHub Actions 통과, 옛 업데이트 코드로 0.1.x → 0.2.1까지 실제 릴리스 자동 업데이트,
  **공통 AppUpdater로 실제 0.2.2 앱이 0.2.3을 찾아 스스로 설치하고 다시 켜짐**(2026-11-25, 약 90초, 서명 확인),
  **이 Mac에서 GitHub의 0.2.3 dmg를 `/Applications`에 넣고 켜니 0.2.4를 찾아 스스로 설치하고 다시 켜짐**(2026-12-06, 약 30초),
  화면은 화면 밖 렌더로 확인(가운데 단추, 아이콘 보기, 영어, 충돌 판, 기록 창, 첫 실행 안내).
- 확인하지 못한 것 (사용자가 써 보면서 확인할 것):
  - 실제 마우스 끌어다 놓기, 탭 여러 개에 저장소 여러 개, 실제 GitHub에 100MB 넘는 LFS 올리기, 큰 업로드 중 취소.
  - Google Drive 미러링을 쓰는 Mac에서 내 드라이브가 보이는지 — 0.1.6에서 고쳤지만 사용자 확인 전(이 Mac에는 Google Drive가 없다).
  - 실제 GitHub에서 새 저장소 만들기, 작업 끝 알림, 저장소 열 때 gh 로그인 확인(만료된 로그인으로).

### 사용자 환경에서 알게 된 것

- 다른 Mac은 Google Drive를 **미러링**으로 쓴다: 실제 파일은 `~/My Drive`, `~/Library/CloudStorage/GoogleDrive-…/My Drive`와 `~/Google Drive`는 바로가기(심볼릭 링크).
  계정 폴더 자체는 터미널에서도 "Operation not permitted". → `Places.googleMyDrives`가 바로가기를 풀어 실제 폴더 하나로 보여 준다. `FileItem.list`는 폴더가 바로가기면 실제 경로로 읽는다(URL로 읽으면 "Not a directory").
- 회사 네트워크라 GitHub API 로그인 없는 요청이 한도(시간당 60번)에 자주 걸린다(403). 업데이트 확인은 릴리스 페이지로 대신한다.

## 다음에 할 일

1. 사용자가 0.2.4를 써 보고 알려 주는 문제 고치기. 위 "확인하지 못한 것"을 먼저 봐 달라고 안내한다.
2. 다음 버전(0.2.5)을 낼 때: 위 "릴리스 순서". 실제 업데이트 확인은 옛 릴리스 dmg를 받아 `open -n -g 앱 --args -autoInstallUpdates YES -lastUpdateCheck '<date>2020-01-01T00:00:00Z</date>'`로 켜고 버전이 바뀌는지 본다.
3. GitHub Actions의 macOS 실행기가 붐비면 시험이 시작도 못 하고 실패한다("not acquired by Runner"). 코드 문제가 아니니 다시 돌린다.
4. README용 스크린샷 — 개인 내용이 찍힐 수 있어 사용자가 찍는다.

## 다른 Mac에서 이어서 하기

공통 규칙 폴더 `../mac-app`이 필요해요(GitHub 비공개 저장소 `eddieee-git/mac-app`). 받는 방법, 폴더 이름, 서명 키 옮기기는
[../mac-app/CLAUDE.md](../mac-app/CLAUDE.md)의 "다른 Mac에서 이어서 하기"에 있어요. 짧게:

```bash
mkdir -p ~/Developer && cd ~/Developer
gh repo clone eddieee-git/mac-app mac-app
gh repo clone eddieee-git/mac-app-gitty Gitty
```

새 버전을 내려면 이 Mac 키체인의 "Gitty Update Signing" 키를 `swift scripts/update-signing.swift export`/`import`로 옮겨야 해요(GitHub에 올리지 않음).
테스트에는 Command Line Tools, `gh`(로그인), `git-lfs`가 필요해요.

## 일하는 방식 (사용자와 정한 것)

- 답은 한국어로.
- **화면을 바꾸는 일은 먼저 시안을 보여 주고** 사용자가 정한 뒤 만든다.
- 커밋·릴리스는 사용자가 말할 때만. 보통 "먼저 써볼게요" → 써 본 뒤 "릴리스". 고친 것만 있으면 패치 버전(0.2.x)을 올린다.
- 고친 뒤에는 `./scripts/build-app.sh`로 만들고, 켜 둔 Gitty를 끝낸 다음 `build/Gitty.app`을 다시 열어 둔다(`open`만 하면 옛 앱이 앞으로 나올 뿐이다).
