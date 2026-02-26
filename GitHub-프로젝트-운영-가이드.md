## 1. 문서 목적

ABMS 팀의 GitHub 운영 규칙을 **작업 가능한 기준**으로 통일하기 위한 문서이다.



## 2. ABMS GitHub 운영 원칙

### 2.1 작업 단위
이슈는 **1~2일 내 완료 가능한 크기**로 쪼개는 것을 기본으로 한다.

- **기본 단위:** 1~2일
- **큰 요구사항 처리:** Epic을 만들고 하위 이슈로 분리
- **목표:** 요구사항 변경 시 재우선순위가 가능한 상태 유지


### 2.2 보드 워크플로우
보드 상태는 **Todo -> In Progress -> In Review -> Done** 순서로 고정한다.

- **Todo:** 시작 전 대기 이슈
- **In Progress:** 개발 중 이슈
- **In Review:** PR 생성 후 리뷰 대기/진행 중
- **Done:** 머지 완료 + 반영 확인 완료


### 2.3 브랜치 전략
브랜치 전략은 **Trunk-based**를 사용한다.

- **기준 브랜치:** `main`
- **작업 브랜치:** `feature/*`, `fix/*`, `refactor/*`, `hotfix/*`, `chore/*`, `docs/*`
- **이슈 번호 명시:** `feature/<이슈번호>-<slug>` 이슈번호를 앞에 명시
- **운영 원칙:** `main` 직접 푸시 금지, PR로만 머지, 머지 후 작업 브랜치 삭제

**예시**
```text
feature/<이슈번호>-employee-search
fix/<이슈번호>-login-timeout
refactor/<이슈번호>-order-service-split
hotfix/<이슈번호>-payment-null-pointer
```


### 2.4 배포 전략과 태그
배포는 **태그 기반 승인 배포**를 기본으로 한다.

- **main 머지 시점:** 자동 빌드/테스트만 수행
- **운영 배포:** 태그 생성 후 수동 승인
- **태그 규칙:** `vMAJOR.MINOR.PATCH` (MVP 단계는 `0.x.y`)
- **롤백:** 이전 안정 태그로 재배포


### 2.5 PR 규칙
PR은 **CI 통과 + 팀원 1명 승인**을 머지 최소 조건으로 한다.

- **머지 원칙:** PR 작성자와 머지 담당자 분리
- **hotfix 예외:** 셀프 머지 허용, 단 24시간 내 사후 리뷰 필수
- **검증 공통:** 로컬 핵심 시나리오 검증 후 PR 생성

**예시**
```bash
./gradlew test      # 성공 시 BUILD SUCCESSFUL 출력
npm run lint        # 실패 시 파일/라인 단위 lint 에러 출력
npm run typecheck   # 실패 시 타입 오류 경로와 원인 출력
```


### 2.6 우선순위와 라벨
우선순위는 **P0/P1/P2** 3단계로 고정한다.

- **P0:** 24시간 내 착수
- **P1:** 이번 주 내 처리
- **P2:** 여유 슬롯에서 처리

라벨은 `type/*`, `priority/*`, `status/*` 3계층으로 운영한다.

- **type:** `type/feature`, `type/bug`, `type/refactor`, `type/chore`
- **priority:** `priority/P0`, `priority/P1`, `priority/P2`
- **status:** `status/ready`, `status/blocked`



## 3. 저장소 기본 설정 체크리스트

### 3.1 브랜치 보호
`main` 브랜치에 아래 조건을 적용한다.

- **필수 체크:** CI 성공 상태에서만 머지 허용
- **필수 승인:** 최소 1명 승인
- **권장 옵션:** 리뷰 대화 미해결 시 머지 금지, force push 금지


### 3.2 프로젝트 보드
Projects 보드에 아래 상태 필드를 구성한다.

- **Status:** Todo / In Progress / In Review / Done
- **Priority:** P0 / P1 / P2
- **Type:** Feature / Bug / Refactor / Chore


### 3.3 라벨 생성
아래 라벨 9개를 먼저 생성한다.

```text
type/feature
type/bug
type/refactor
type/chore
priority/P0
priority/P1
priority/P2
status/ready
status/blocked
```



## 4. 이슈 템플릿 표준

### 4.1 작성 원칙
이슈 템플릿은 **작업 품질을 일정하게 맞추기 위한 최소 입력 폼**이다.

- **필수 입력:** 작업 유형, 우선순위, 작업 요약, 완료 조건
- **완료 조건 작성:** 체크 가능한 문장으로 작성
- **운영 원칙:** 이슈 생성 시 `type/*` 1개 + `priority/*` 1개를 반드시 지정


### 4.2 예시 파일
`.github/ISSUE_TEMPLATE/work-item.yml`
```yaml
name: 작업 이슈
description: 기능/버그/리팩토링/잡무 이슈를 표준 형식으로 등록합니다.
title: "[type] "
body:
  - type: markdown
    attributes:
      value: |
        이 템플릿은 1~2일 단위 작업을 기준으로 합니다.
        생성 후 라벨을 아래 규칙대로 반드시 지정하세요.
        - type/* 1개: type/feature, type/bug, type/refactor, type/chore
        - priority/* 1개: priority/P0, priority/P1, priority/P2

  - type: dropdown
    id: issue_type
    attributes:
      label: 작업 유형
      description: 라벨 type/* 와 동일하게 선택하세요.
      options:
        - feature
        - bug
        - refactor
        - chore
    validations:
      required: true

  - type: dropdown
    id: priority
    attributes:
      label: 우선순위
      description: 라벨 priority/* 와 동일하게 선택하세요.
      options:
        - P0 (24시간 내 착수)
        - P1 (이번 주 처리)
        - P2 (여유 슬롯 처리)
    validations:
      required: true

  - type: textarea
    id: summary
    attributes:
      label: 작업 요약
      description: 무엇을 왜 하는지 3~5줄로 작성하세요.
      placeholder: |
        예) 직원 검색에서 부서 필터를 추가합니다.
        데모 시나리오에서 검색 정확도를 높이기 위한 작업입니다.
    validations:
      required: true

  - type: textarea
    id: acceptance_criteria
    attributes:
      label: 완료 조건 (Acceptance Criteria)
      description: 체크 가능한 조건으로 작성하세요.
      placeholder: |
        - [ ] 부서 필터로 검색 결과가 제한된다.
        - [ ] 관련 테스트가 추가/수정되었다.
        - [ ] 문서 영향이 있으면 반영했다.
    validations:
      required: true

  - type: textarea
    id: related_issues
    attributes:
      label: 관련 이슈 (선택)
      description: 관련 이슈가 있으면 번호를 연결하세요.
      placeholder: |
        Parent #45
        Refs #123
        Blocked by #67
    validations:
      required: false
```



## 5. PR 템플릿 표준

### 5.1 작성 원칙
PR 템플릿은 **리뷰어가 빠르게 판단할 수 있는 정보**를 강제한다.

- **필수 항목:** 변경 요약, 관련 이슈, 검증, 영향도
- **핵심 목적:** 누락 방지와 머지 기준 일관화


### 5.2 예시 파일
`.github/pull_request_template.md`
```markdown
## 변경 요약
- 무엇을, 왜 변경했는지 1~3줄로 작성

## 관련 이슈 (필수)
- Closes #
- Refs #

## 핵심 검증 (필수)
- [ ] 로컬에서 핵심 시나리오를 검증했다.
- 검증 내용 요약:
  -

## 증빙 자료 (조건부 필수)
- [ ] UI 변경 없음
- [ ] UI 변경 있음: Before/After 캡처 첨부
- [ ] 동작 흐름 확인 필요: GIF/MP4 첨부
- 첨부 링크/설명:
  -

## 영향도 (필수)
- API 변경: [ ] 있음 [ ] 없음
- DB 스키마/데이터 마이그레이션: [ ] 있음 [ ] 없음
- ENV 변수 추가/변경: [ ] 있음 [ ] 없음

## 리뷰/머지 체크
- [ ] 팀원 1명 승인 완료
- [ ] CI 체크 통과

## Hotfix 예외
- [ ] 이 PR은 `hotfix/*` 이다.
- [ ] 사후 리뷰 이슈를 생성했고 24시간 내 리뷰한다.
```



## 6. 운영 루틴

### 6.1 일일 동기화 규칙
매일 10분 동기화에서 우선순위를 재조정한다.

- **변경 가능 항목:** `priority/*`, `status/*`
- **처리 순서:** P0 -> P1 -> P2
- **결정 원칙:** 긴급도보다 사용자 영향도와 차단 위험을 우선 평가


### 6.2 이슈부터 배포까지 흐름
이슈, PR, 배포를 하나의 흐름으로 관리한다.

```mermaid
flowchart LR
  A["Issue 생성"] --> B["브랜치 생성"]
  B --> C["개발 + 로컬 검증"]
  C --> D["PR 생성"]
  D --> E["리뷰 + CI 통과"]
  E --> F["main 머지"]
  F --> G["태그 생성"]
  G --> H["승인 후 배포"]
```


### 6.3 Done 기준
`Done`은 단순 머지가 아니라 **검증과 반영 확인까지 완료된 상태**이다.

- **필수 조건:** PR 머지 완료, CI 성공, 완료 조건 충족
- **조건부 항목:** 운영 문서/화면 증빙/마이그레이션 반영 확인



## 7. 핵심 포인트 정리

- **작업 단위:** 1~2일 이슈로 분할
- **브랜치 운영:** Trunk-based + `main` 보호
- **리뷰 기준:** CI 통과 + 1명 승인
- **우선순위:** P0/P1/P2 단일 체계
- **배포 기준:** 태그 기반 승인 배포
