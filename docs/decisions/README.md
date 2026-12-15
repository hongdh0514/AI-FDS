# 설계 결정 기록 (ADR)

선택지를 비교해 정한 중요한 설계 결정을 기록한다. ADR(Architecture Decision Record)은 "왜 이렇게 만들었는가"를 나중에 다시 설명할 수 있게 남기는 문서다.

## 작성 기준

- 모든 결정을 ADR로 쓰지 않는다. 선택지를 실제로 비교한 중요한 결정만 쓴다.
- 한 줄 결정 기록은 PRD 부록 A(`DEC-…`)에 있다. ADR에는 관련 DEC를 적고, PRD의 해당 DEC 행에 ADR 번호를 적어 서로 연결한다.
- 양식: [`_template.md`](_template.md)
- 파일명: `ADR-NNNN-주제.md`. 주제 부분은 영문 소문자와 하이픈만 쓴다.
- 결정이 바뀌면 기존 ADR을 지우지 않고 상태를 "대체됨"으로 바꾼 뒤 새 ADR을 쓴다.

## 목록

| 번호 | 제목 | 상태 | 관련 결정 |
|---|---|---|---|
| [ADR-0001](ADR-0001-decision-explanation-separation.md) | 판정은 규칙·ML이 하고 LLM은 설명만 한다 | 승인 | PR-01, DEC-D2, DEC-D3, DEC-D9 (관련: DEC-D4) |
| [ADR-0002](ADR-0002-risk-score-formula-and-versioning.md) | 위험 점수 산식 v1과 점수 기준 버전 관리 | 승인 | DEC-C12, DEC-C13, DEC-C14 (관련: DEC-C6, DEC-C8) |
| [ADR-0003](ADR-0003-transaction-types-and-inflow-history.md) | 거래 유형 3종, `TRANSFER` 단일 기록, FP-05 자금 유입 이력 기준 | 승인 | DEC-B8~B12, DEC-C18~C20 |

> ADR-0001~0003은 결정 이후에 작성한 사후 기록이다. PRD에 없던 선택지와 이유는 각 ADR 안에 "사후 정리(2026-12-15)"로 구분해 표시했다.

> 배치·단건 분석의 단일 탐지 모듈(DEC-C10, DEC-C11)에 대한 ADR은 구현 단계에서 작성한다.
