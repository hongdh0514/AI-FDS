# 01. 저장소 초기 설정과 Git 작업 흐름

| 항목 | 내용 |
|---|---|
| 날짜 | 작업 2026-12-07 ~ 2026-12-15 / 작성 2026-12-15 (사후 작성) |
| 브랜치 / PR | 작업: `docs/prd-v0.6` [#1](https://github.com/hongdh0514/AI-FDS/pull/1), `docs/documentation-rules` [#2](https://github.com/hongdh0514/AI-FDS/pull/2) / 작성: `docs/retro-adr-and-notes` [#3](https://github.com/hongdh0514/AI-FDS/pull/3) |
| 관련 요구사항 | DEC-F4 (main + feature 브랜치), NFR-SEC-02 (비밀정보 관리), PR-07 (재현성) |

## 1. 이번 작업에서 만든 것과 이유

| 만든 것 | 이유 |
|---|---|
| 로컬 Git 저장소와 첫 커밋 (`.gitignore`, `README.md`) | 프로젝트의 변경 이력을 처음부터 기록하기 위해 |
| GitHub 원격 저장소 연결 (`origin`) | 공개 포트폴리오로 보여주고, 다른 PC에서도 받을 수 있게 하기 위해 |
| Python용 `.gitignore` | 가상환경, 캐시, `.env`(비밀정보), 로그가 저장소에 올라가지 않게 하기 위해 |
| feature 브랜치 → PR → 병합 → 브랜치 삭제 흐름 | `main`을 항상 검토된 상태로 유지하고, 변경 단위마다 기록(PR)을 남기기 위해 |
| `.gitattributes`로 줄바꿈 LF 고정 | Windows에서 생긴 CRLF가 저장소에 섞이지 않게 하기 위해 (자세한 내용은 [03](03-documentation-rules.md)) |

## 2. 관련 개념

### 저장소, 커밋, 원격
- **저장소(repository)**: 파일과 그 변경 이력을 함께 보관하는 곳이다. `git init`으로 만든다.
- **커밋(commit)**: 특정 시점의 파일 상태를 메시지와 함께 저장한 기록이다. 게임의 세이브 포인트와 비슷하다.
- **원격(remote)**: 다른 곳(여기서는 GitHub)에 있는 같은 저장소다. 관례상 이름을 `origin`으로 붙인다.
- **push / pull**: 내 커밋을 원격으로 올리는 것이 push, 원격의 커밋을 내려받는 것이 pull이다.

### 브랜치와 feature 브랜치
- **브랜치(branch)**: 커밋이 이어지는 하나의 줄기다. 기본 줄기는 `main`이다.
- **feature 브랜치**: 작업 하나를 위해 `main`에서 갈라져 나온 브랜치다. 예: `docs/prd-v0.6`. 작업이 끝나기 전까지 `main`은 영향을 받지 않는다.

### Pull Request(PR)와 병합
- **PR**: "이 브랜치의 변경을 `main`에 합쳐 주세요"라는 요청이다. 변경 파일, 커밋 목록, 설명을 한곳에서 보고 검토할 수 있다.
- **병합(merge)**: PR의 커밋을 `main`에 합치는 것이다. 이 저장소에서는 GitHub의 병합 버튼으로 합쳤고, 그 결과 `Merge pull request #1 …` 같은 **병합 커밋**이 생겼다.
- **PR 자동 반영**: PR은 특정 커밋이 아니라 **브랜치**를 가리킨다. 그래서 PR을 만든 뒤 같은 브랜치에 커밋을 더 푸시하면 PR에 자동으로 추가된다. PR #2에서 학습 노트의 PR 번호를 채운 두 번째 커밋이 이렇게 들어갔다. 푸시 직후에는 GitHub 반영까지 잠깐 시간이 걸려 커밋이 1개로 보이기도 했다.

### fast-forward pull
병합 후 로컬 `main`에서 `git pull --ff-only`를 하면, 로컬에 없던 커밋을 이어 붙이기만 한다(fast-forward). 로컬과 원격이 서로 다른 커밋을 갖고 있으면 실패하므로, 의도하지 않은 병합 커밋이 로컬에서 생기는 것을 막아 준다.

### 브랜치 삭제
- `git branch -d`: **병합된** 브랜치만 지운다. 병합되지 않은 커밋이 있으면 거부하므로 안전하다.
- `git push origin --delete`: 원격 브랜치를 지운다. GitHub의 PR 화면에서 "Restore branch"로 되살릴 수 있다.
- `git fetch --prune`: 원격에서 이미 지워진 브랜치를 로컬의 원격 목록(`remotes/origin/...`)에서도 정리한다.

### LF와 CRLF
줄바꿈 문자는 운영체제마다 다르다(LF: Linux·macOS, CRLF: Windows). 이 PC는 Git 설정 `core.autocrlf=true` 때문에 저장소의 LF 파일을 작업 폴더에 CRLF로 풀어 놓고 있었다. 저장소에 `.gitattributes`를 두어 모든 PC에서 LF로 통일했다.

## 3. 핵심 코드 흐름

코드 대신 이 저장소에서 쓴 명령의 흐름이다. 초기 설정·원격 연결 단계는 실행한 명령이 기록으로 남아 있지 않아 일반적인 순서로 적었다. 나머지 단계는 PR #1, #2 작업에서 실제로 실행한 명령이다.

| 단계 | 명령 | 하는 일 |
|---|---|---|
| 초기 설정 | `git init` → `git add` → `git commit` | 로컬 저장소를 만들고 첫 커밋을 만든다 |
| 원격 연결 | `git remote add origin <URL>` → `git push -u origin main` | GitHub에 만든 저장소와 연결하고 첫 푸시를 한다 |
| 작업 시작 | `git switch -c docs/…` | `main`에서 feature 브랜치를 만든다 |
| 커밋 전 확인 | `git diff --cached --stat`, `git diff --cached --check` | 커밋될 파일과 공백 오류를 확인한다 |
| 커밋·푸시 | `git commit -m "docs: …"` → `git push -u origin docs/…` | 브랜치를 원격에 올린다 |
| PR 생성 | `gh pr create --base main --head docs/…` | GitHub CLI로 PR을 만든다 |
| 병합 | GitHub 웹의 병합 버튼 | 사용자가 직접 병합한다 |
| 동기화 | `git switch main` → `git pull --ff-only` | 병합 결과를 로컬 `main`에 반영한다 |
| 정리 | `git branch -d docs/…` → `git push origin --delete docs/…` | 병합된 브랜치를 지운다 |

## 4. 동작 순서

PR #2를 예로 든 feature 브랜치 작업 흐름이다.

```mermaid
sequenceDiagram
    participant L as 로컬 저장소
    participant O as GitHub (origin)
    participant U as 사용자
    L->>L: git switch -c docs/documentation-rules
    L->>L: 파일 작성, git add, git commit
    L->>O: git push -u origin docs/documentation-rules
    L->>O: gh pr create (PR #2)
    L->>L: PR 번호를 문서에 채우고 git commit
    L->>O: git push (같은 브랜치)
    O->>O: PR #2에 두 번째 커밋 자동 반영
    U->>O: GitHub에서 병합 (병합 커밋 생성)
    O->>L: git switch main, git pull --ff-only
    L->>L: git branch -d docs/documentation-rules
    L->>O: git push origin --delete docs/documentation-rules
```

1. `main`에서 feature 브랜치를 만들고, 그 브랜치에서만 파일을 수정하고 커밋한다.
2. 브랜치를 원격에 푸시하고 PR을 만든다.
3. PR을 만든 뒤 같은 브랜치에 푸시한 커밋은 PR에 자동으로 추가된다.
4. 사용자가 GitHub에서 병합하면 `main`에 병합 커밋이 생긴다.
5. 로컬 `main`을 fast-forward로 동기화하고, 병합된 브랜치를 로컬과 원격에서 지운다.

## 5. 직접 설명해 보기

1. `main`에 바로 커밋하지 않고 feature 브랜치와 PR을 거치는 이유는 무엇인가?
2. PR을 만든 뒤 같은 브랜치에 푸시한 커밋이 PR에 자동으로 들어가는 이유는 무엇인가?
3. `git pull`과 `git pull --ff-only`는 어떻게 다르고, 왜 `--ff-only`를 썼는가?
4. `git branch -d`와 `git branch -D`의 차이는 무엇이고, 브랜치를 지워도 되는지 무엇으로 확인했는가?
5. `.gitignore`와 `.gitattributes`는 각각 어떤 문제를 해결하는가?
