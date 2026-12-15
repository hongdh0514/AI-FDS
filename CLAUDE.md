# CLAUDE.md

AI-FDS 저장소에서 Claude Code가 따르는 작업 규칙이다.

## 프로젝트

- AI 기반 금융 이상 거래 탐지 시스템(FDS) 프로토타입이다. 교육·포트폴리오용이며 실서비스가 아니다.
- GitHub **Public** 저장소다. 다른 사람이 읽어도 이해되고, 저장소 주인이 직접 설명할 수 있어야 한다.
- 요구사항의 기준 문서는 `docs/requirements/PRD.md`다. 구현은 PRD의 요구사항 ID(FR, NFR, AC 등)를 따른다.

## 문서 구조

| 경로 | 용도 |
|---|---|
| `README.md` | 외부 공개용: 소개, 아키텍처 요약, 실행 방법, 결과, 한계 |
| `docs/requirements/` | PRD, 기능 명세 |
| `docs/architecture/` | 시스템 구조, 데이터 흐름, 모듈별 동작 설명 |
| `docs/decisions/` | 설계 결정 기록(ADR): 배경, 선택지, 결정, 이유, 영향 |
| `docs/learning/` | 작업 단위 학습 노트 |

## 문서화 규칙

1. 기능을 구현하거나 설계를 바꾸면, 관련 `docs/architecture/` 문서를 같은 PR에서 갱신한다.
2. 선택지를 비교해 정한 중요한 설계 결정은 ADR로 기록한다.
   - 양식: `docs/decisions/_template.md`
   - 파일명: `ADR-NNNN-주제.md` 형식이며, 주제 부분은 **영문 소문자와 하이픈**만 쓴다. 예: `ADR-0001-decision-explanation-separation.md`
   - ADR에 관련 PRD 결정(`DEC-…`)을 적고, PRD의 해당 DEC 행에 ADR 번호를 적어 서로 연결한다.
   - `docs/decisions/README.md` 목록을 갱신한다.
3. 작업 단위(보통 PR 1개)마다 `docs/learning/`에 학습 노트를 작성한다.
   - 양식: `docs/learning/_template.md`
   - 파일명: `NN-주제.md` 형식(두 자리 순번)이며, 주제 부분은 **영문 소문자와 하이픈**만 쓴다. 예: `03-documentation-rules.md`
   - 포함할 내용:
     - 이번 작업에서 만든 것과 그 이유
     - 관련 개념 설명 (비전공자도 이해할 수준)
     - 핵심 코드 흐름 해설 (파일·함수 단위)
     - 요청이 들어와 결과가 나오기까지의 동작 순서
     - 직접 설명해 보기 질문 3~5개 (답은 쓰지 않는다. 면접 대비용)
   - `docs/learning/README.md` 목록을 갱신한다.
4. 다이어그램은 GitHub에서 렌더링되는 Mermaid로 그린다. 이미지 파일은 꼭 필요할 때만 쓴다.
5. 문서는 한국어로 쓴다. 코드 식별자(함수명, 변수명, 거래 유형 코드 등)와 기술 용어는 원문을 유지하고, 필요하면 영어를 병기한다.
6. 공개 저장소이므로 비밀정보(API 키, 토큰, `.env`), 개인정보, 실제 금융 데이터(실제 계좌번호 등)를 넣지 않는다. 예시는 가상 값만 쓴다.

## 작업 방식

1. 작업 전에 현재 브랜치와 `git status`를 확인해 보고한다.
2. 작업은 feature 브랜치에서 한다. `main`에 직접 커밋하지 않는다.
   - 브랜치 이름 예: `docs/…`, `feat/…`, `fix/…`, `chore/…`
3. 읽기 전용 점검과 파일 수정을 구분한다. 파일 수정, 커밋, 푸시, PR 생성은 사용자 승인 후에 한다.
   - PR은 실행할 `gh` 명령을 먼저 보여주고 승인을 받는다.
4. 커밋 전에 `git diff --cached`(또는 `--stat`)와 `git diff --cached --check` 결과를 보여준다.
5. 병합은 사용자가 GitHub에서 직접 한다. Claude는 병합하지 않는다.
6. PRD의 `[미결정]`(TBD)과 `[확인 필요]` 항목은 임의로 확정하지 않는다. 결정이 필요하면 선택지를 제시하고 사용자에게 묻는다.
7. PRD를 수정하면 문서 버전과 변경 이력을 함께 갱신하고, 요구사항 ID 중복과 미정의 참조를 검사한다. 기존 ID는 바꾸거나 다시 쓰지 않는다.
8. 문서에 PR 번호가 필요하면 PR 생성 후 같은 브랜치에 커밋해 채운다.

## Git 규칙

- 커밋 메시지는 `종류: 요약` 형식으로 쓴다 (`docs:`, `feat:`, `fix:`, `test:`, `chore:`, `refactor:`).
- Claude Code가 만든 커밋은 메시지 끝에 `Co-Authored-By:` 줄을 붙인다.
- PR 본문 마지막 줄에 Claude Code 생성 표시를 남긴다:
  `🤖 Generated with [Claude Code](https://claude.com/claude-code)`
- 텍스트 파일 줄바꿈은 LF다 (`.gitattributes`, `.editorconfig`). Windows 명령 프롬프트 스크립트(`.bat`, `.cmd`)만 CRLF다. `.ps1`은 LF다.
