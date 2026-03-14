# Claude Code + GitHub Pages 사전 세팅 가이드
> 딱 한 번만 해두면 이후 코드 수정·커밋·푸시·배포는 Claude Code가 다 합니다

---

## 이 가이드가 필요한 이유

Claude Code와 함께 웹 프로젝트를 만들면, 코드 작성은 물론
**GitHub 업로드(커밋·푸시)와 GitHub Pages 배포까지 Claude Code가 자동으로** 처리해 줍니다.

단, 그러려면 내 PC에 **딱 한 번** 아래 도구들을 설치하고 인증해 둬야 합니다.
이후에는 Claude Code에게 말로 지시만 하면 됩니다.

---

## 사전 준비

- Windows PC
- GitHub 계정 ([github.com](https://github.com) 에서 무료 가입)

---

## Step 1. Git 설치 확인

터미널(PowerShell 또는 명령 프롬프트)을 열고:

```bash
git --version
```

버전 번호가 나오면 OK. 없으면 [git-scm.com](https://git-scm.com) 에서 설치 후 터미널 재시작.

---

## Step 2. Git 사용자 정보 등록

커밋 기록에 내 이름이 남도록 한 번만 설정합니다.

```bash
git config --global user.name "내이름"
git config --global user.email "내이메일@gmail.com"
```

---

## Step 3. GitHub CLI 설치

Claude Code가 GitHub 저장소를 만들고 Pages를 활성화할 때 사용하는 도구입니다.

```bash
winget install GitHub.cli
```

설치 후 **터미널을 완전히 닫았다가 새로 열기** (필수!)

설치 확인:

```bash
gh --version
```

---

## Step 4. GitHub 로그인 — 가장 중요한 단계

Claude Code가 내 GitHub 계정에 접근할 수 있도록 한 번만 인증합니다.

```bash
gh auth login
```

화살표 키로 선택, 엔터로 확인합니다:

```
? Where do you use GitHub?              →  GitHub.com             ← 엔터
? What is your preferred protocol?      →  HTTPS                  ← 엔터
? How would you like to authenticate?   →  Login with a web browser  ← 엔터
```

그러면 이런 화면이 나옵니다:

```
! First copy your one-time code: XXXX-XXXX
Press Enter to open github.com in your browser...
```

**순서대로 하세요:**

1. `XXXX-XXXX` 코드를 **복사** (드래그 후 Ctrl+C)
2. **엔터** 누르기 → 브라우저가 자동으로 열림
3. 브라우저에 복사한 코드 **붙여넣기** → Continue 클릭
4. "Authorize GitHub CLI" 클릭
5. 터미널에 `✓ Logged in as 내아이디` 확인

> 브라우저가 자동으로 안 열리면 `https://github.com/login/device` 직접 접속 후 코드 입력

---

## Step 5. 인증 확인

```bash
gh auth status
```

`Logged in to github.com` 이 보이면 모든 세팅 완료입니다.

---

## 세팅 완료 후 — Claude Code에게 말로만 하면 됩니다

이제 Claude Code와 대화하면서 이렇게 말하면 알아서 처리됩니다:

> "GitHub 저장소 만들고 배포해줘"
> "수정한 내용 커밋하고 푸시해줘"
> "GitHub Pages로 배포해줘"

코드 수정, 커밋, 푸시, GitHub Pages 배포까지 **사용자가 직접 할 일은 없습니다.**
Claude Code가 내부적으로 모두 처리합니다.

---

## Claude Code가 내부적으로 하는 일 (원리 이해용)

말로 지시하면 Claude Code가 실제로 아래 명령들을 순서대로 실행합니다.
직접 입력할 필요는 없지만, 무슨 일이 일어나는지 알아두면 좋습니다.

### 1단계 — 프로젝트를 Git으로 관리 시작
```bash
git init          # 현재 폴더를 Git 저장소로 초기화
git add .         # 모든 파일을 커밋 대상으로 추가
git commit -m "첫 번째 커밋"   # 변경 내역을 스냅샷으로 저장
```

### 2단계 — GitHub에 저장소 생성 후 업로드
```bash
gh repo create 아이디/저장소명 --public   # GitHub에 새 저장소 생성
git push -u origin master               # 내 PC 코드를 GitHub에 업로드
```

### 3단계 — GitHub Pages 활성화 (웹사이트 공개)
```bash
gh api repos/아이디/저장소명/pages \
  --method POST \
  --field source[branch]=master \
  --field source[path]=/
# → https://아이디.github.io/저장소명/ 주소로 사이트 공개
```

### 이후 수정할 때마다
```bash
git add .
git commit -m "수정 내용 설명"
git push origin master   # push 하면 1~2분 후 사이트에 자동 반영
```

> **핵심 개념**
> - `git` : 코드 변경 이력을 관리하는 도구 (로컬 PC)
> - `gh` : GitHub 서비스를 터미널에서 제어하는 도구 (인터넷)
> - `GitHub Pages` : GitHub 저장소를 그대로 웹사이트로 공개해 주는 무료 호스팅 서비스
> - `push` : 내 PC의 코드를 GitHub 서버로 업로드하는 행위

---

## 자주 생기는 문제

| 증상 | 해결 |
|------|------|
| `gh: command not found` | 터미널 완전히 닫고 새로 열기 |
| 브라우저가 자동으로 안 열림 | `https://github.com/login/device` 직접 접속 후 코드 입력 |
| push 권한 오류 | `gh auth login` 다시 실행 |
| 배포 후 사이트가 404 | 2~3분 기다린 후 새로고침 |

---

## 요약

```
1. git 설치 확인
2. git config --global user.name / user.email  ← 이름·이메일 등록
3. winget install GitHub.cli                   ← GitHub CLI 설치
4. gh auth login                               ← 코드 복사 → 브라우저 인증
5. gh auth status                              ← 완료 확인
```

**이 5단계가 끝나면 Claude Code가 코드 수정·커밋·푸시·배포를 모두 처리합니다.**
