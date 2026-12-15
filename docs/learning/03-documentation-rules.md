# 03. 문서화 규칙과 줄바꿈 설정

| 항목 | 내용 |
|---|---|
| 날짜 | 2026-12-15 |
| 브랜치 / PR | `docs/documentation-rules` / [#2](https://github.com/hongdh0514/AI-FDS/pull/2) |
| 관련 요구사항 | NFR-DOC-01 (한국어 중심 문서), NFR-SEC-02 (비밀정보 관리), PR-07 (재현성) |

## 1. 이번 작업에서 만든 것과 이유

| 만든 것 | 이유 |
|---|---|
| `CLAUDE.md` | Claude Code가 매 작업마다 같은 규칙(브랜치, 승인 절차, 문서화)을 따르게 하기 위해 |
| `docs/architecture/`, `docs/decisions/`, `docs/learning/` 폴더와 목록(README.md) | 문서를 용도별로 나눠 찾기 쉽게 하고, 각 폴더에서 무엇을 써야 하는지 알 수 있게 하기 위해 |
| ADR·학습 노트 양식(`_template.md`) | 문서마다 항목이 달라지지 않게 같은 틀로 쓰기 위해 |
| `.gitattributes` | Windows와 다른 운영체제에서 줄바꿈이 섞이지 않게 저장소의 텍스트 파일을 LF로 고정하기 위해 |
| `.editorconfig` | 편집기가 새 파일을 처음부터 UTF-8, LF, 파일 끝 개행으로 만들게 하기 위해 |
| `README.md` 제목·소개 | 저장소 이름(`AI-FDS`)과 제목(`AI_FDS`)의 표기 차이를 맞추고, 처음 방문한 사람이 프로젝트를 한 줄로 알 수 있게 하기 위해 |

이 저장소는 공개 포트폴리오이자 학습용이다. 코드가 늘어나기 전에 "어디에 무엇을 쓰는가"를 먼저 정해 두면, 이후 작업마다 문서가 같은 자리에 같은 형식으로 쌓인다.

## 2. 관련 개념

### CLAUDE.md
Claude Code가 저장소에서 작업을 시작할 때 자동으로 읽는 안내 파일이다. 사람에게 주는 업무 매뉴얼과 비슷하다. 매번 읽히므로 긴 설명보다 지켜야 할 규칙을 짧게 쓴다.

### ADR (Architecture Decision Record, 설계 결정 기록)
"무엇을 정했는가"뿐 아니라 "왜 그렇게 정했는가"를 남기는 문서다. 배경, 고려한 선택지, 결정, 이유, 영향을 쓴다. 시간이 지나 같은 질문("왜 LLM이 판정하지 않나요?")을 받았을 때 근거를 바로 보여줄 수 있다. PRD의 결정 기록(DEC)은 한 줄 요약이고, ADR은 그중 중요한 결정의 긴 설명이다.

### 줄바꿈 문자: LF와 CRLF
텍스트 파일의 "줄이 바뀐다"는 표시는 보이지 않는 문자로 저장된다.

- **LF** (`\n`): Linux, macOS, 그리고 대부분의 개발 도구가 쓰는 방식
- **CRLF** (`\r\n`): Windows의 전통적인 방식

같은 파일을 여러 운영체제에서 고치면 줄바꿈이 섞이고, 내용은 같은데 모든 줄이 바뀐 것처럼 보이는 diff가 생길 수 있다.

### core.autocrlf와 .gitattributes
- `core.autocrlf`는 **각 PC의 Git 설정**이다. 이 PC는 `true`라서 체크아웃할 때 LF를 CRLF로 바꿔 작업 폴더에 풀어 놓고 있었다.
- `.gitattributes`는 **저장소에 커밋되는 규칙**이다. 저장소를 받은 모든 사람에게 같은 규칙이 적용되고, 개인 설정보다 우선한다.
- `* text=auto eol=lf`의 뜻:
  - `text=auto`: Git이 파일 내용을 보고 텍스트인지 판단한다. 텍스트면 저장소에 LF로 저장한다.
  - `eol=lf`: 작업 폴더에 꺼낼 때도 LF로 꺼낸다.
- `binary`: 이미지, 모델 파일처럼 줄바꿈 변환을 하면 깨지는 파일을 변환 대상에서 뺀다.
- 예외: Windows 명령 프롬프트 스크립트(`.bat`, `.cmd`)는 LF로 저장하면 일부 명령이 오동작할 수 있어 CRLF로 둔다. PowerShell 스크립트(`.ps1`)는 LF로도 Windows PowerShell과 PowerShell 7에서 모두 동작하므로 예외로 두지 않았다.

### .editorconfig
편집기(VS Code 등)에게 "이 저장소에서는 이런 형식으로 파일을 저장하라"고 알려주는 파일이다. `.gitattributes`는 Git이 저장하고 꺼낼 때 적용되고, `.editorconfig`는 사람이 편집기에서 저장할 때 적용된다. 둘을 같은 규칙으로 맞춰 두었다.

### Mermaid
텍스트로 다이어그램을 그리는 문법이다. GitHub가 Markdown 안의 ` ```mermaid ` 블록을 그림으로 보여준다. 이미지 파일과 달리 diff로 변경 내용을 볼 수 있다.

## 3. 핵심 코드 흐름

이번 작업은 코드가 아니라 설정·문서 파일이다. 파일별 역할은 다음과 같다.

| 파일 | 구성 요소 | 하는 일 |
|---|---|---|
| `CLAUDE.md` | 문서화 규칙, 작업 방식, Git 규칙 | Claude Code의 작업 기준 |
| `.gitattributes` | `* text=auto eol=lf` | 텍스트 파일 LF 고정 |
| `.gitattributes` | `*.bat`, `*.cmd` → `eol=crlf` | 명령 프롬프트 스크립트만 CRLF 예외 |
| `.gitattributes` | `*.png` 등 → `binary` | 바이너리 파일 변환 제외 |
| `.editorconfig` | `[*]` 섹션 | 편집기 저장 형식 (UTF-8, LF, 파일 끝 개행) |
| `docs/decisions/_template.md` | 배경 → 선택지 → 결정 → 이유 → 영향 | ADR 양식 |
| `docs/learning/_template.md` | 만든 것 → 개념 → 코드 흐름 → 동작 순서 → 질문 | 학습 노트 양식 |

## 4. 동작 순서

`.gitattributes`가 있을 때 파일이 저장소에 들어가고 다시 꺼내지는 순서다.

```mermaid
sequenceDiagram
    participant E as 편집기
    participant W as 작업 폴더
    participant G as Git
    participant R as 저장소(커밋)
    E->>W: 파일 저장 (.editorconfig: UTF-8, LF)
    W->>G: git add
    G->>G: .gitattributes 확인 (text=auto eol=lf)
    G->>R: 텍스트면 LF로 정규화해 저장 (git commit)
    R->>G: git checkout / git clone
    G->>W: eol=lf 규칙대로 LF로 꺼냄
```

1. 편집기가 `.editorconfig`에 따라 파일을 UTF-8, LF로 저장한다.
2. `git add`를 하면 Git이 `.gitattributes`를 보고 텍스트 파일의 줄바꿈을 LF로 맞춰 저장소에 넣는다. 혹시 CRLF로 저장된 파일이 있어도 여기서 LF가 된다.
3. 다른 사람이 저장소를 받거나 브랜치를 바꾸면, Git은 `eol=lf` 규칙에 따라 작업 폴더에도 LF로 꺼낸다. 그 사람의 `core.autocrlf` 설정과 관계없다.
4. 이미 작업 폴더에 CRLF로 풀려 있던 파일은 규칙을 추가해도 자동으로 바뀌지 않는다. 그래서 해당 파일을 다시 체크아웃해 LF로 맞춘다.

## 5. 직접 설명해 보기

1. PRD의 결정 기록(DEC)이 이미 있는데 ADR을 따로 쓰는 이유는 무엇인가?
2. `core.autocrlf` 대신 `.gitattributes`로 줄바꿈을 관리하면 무엇이 달라지는가?
3. `.gitattributes`를 추가한 뒤에도 작업 폴더의 기존 파일이 CRLF로 남아 있는 이유는 무엇인가?
4. `.bat` 파일만 CRLF 예외로 두고 `.ps1`은 LF로 둔 이유는 무엇인가?
5. 다이어그램을 이미지 대신 Mermaid로 그리면 어떤 장점이 있는가?
