# PR 운영 프로세스

작성: 2026-12-06 · 대상: albrechwitz/a11y-color-palette

## 목적과 적용 범위

사용자가 선택한 `stage` 통합 → `main` 배포 구조를 적용한다. alpha는 기존 프로토타입 계열이며 PR 병합 대상으로 사용하지 않는다. 초기화는 PR 정책의 1회 부트스트랩 예외이며 생성 직후 보호 규칙을 적용한다. 이번 초기화는 alpha 기준 커밋에 PR·CI/CD 계획 문서와 PR 템플릿만 추가한 커밋으로 stage/main을 신설한다. 기존 로컬 chore/prettier-config의 미전송 변경은 포함하지 않는다. CI/CD 구축과 실제 배포는 후속 작업이다.

## 기준

| 브랜치 | 역할 | PR 경로와 병합 방식 |
|---|---|---|
| alpha | 기존 프로토타입 | PR 병합 금지. 기존 삭제 보호 유지 |
| stage | 기본 브랜치, 개발 통합 | feat/*, fix/*, docs/*, chore/* → stage: squash |
| main | 배포 기준 | 같은 저장소 stage → main: merge commit |
| stage 동기화 | 승격 후 main의 병합 커밋 반영 | main → stage: merge commit |

작업 브랜치는 최신 stage에서 분기한다. PR 제목과 squash 커밋은 `type(scope): 변경 내용` 형식으로 작성한다. 승격 제목은 `chore(release): stage 승격`, 역동기화는 `chore(sync): main 동기화`를 사용한다. 장기 브랜치 간 squash/rebase는 피한다. main에만 변경이 생기거나 이력 동기화가 필요할 때 main → stage를 merge commit으로 동기화한다. 매 승격 직후 왕복 PR을 의무화하지 않는다. 작업 브랜치만 병합 후 수동 삭제한다. alpha/stage/main은 삭제하지 않는다.

## 절차와 협업

1. 최신 stage에서 작업 브랜치를 만들고 작은 단위로 커밋한다.
2. Draft PR의 base가 stage인지 확인하고 목적, 변경, 검증, 복구 방법을 템플릿에 기록한다.
3. 코드 품질 담당은 변경에 맞는 검증을 수행하고 Git 담당은 base/head, 변경 범위, 커밋과 검증 증거를 교차 확인한다.
4. 검토 의견을 처리하고 Ready로 전환한다. 소유자는 diff와 검증 결과를 읽은 후 지정 방식으로 병합한다.
5. 배포 후보가 준비되면 같은 저장소 stage → main PR을 만든다. 포함 PR, 검증 SHA, 배포 영향, 이전 정상 버전을 기록한다. stage에 커밋이 추가되면 후보 SHA를 갱신하고 다시 검증한다.
6. main 승격은 merge commit으로 처리한다. 향후 CD를 활성화하면 main의 실제 병합 커밋을 재검사·빌드하고 그 artifact만 배포한다. PR artifact를 운영에 바로 배포하지 않는다.
7. 필요한 main → stage 동기화 PR은 merge commit으로 처리한다. 긴급 수정도 fix/* → stage → main 경로를 따른다. main에 직접 push하지 않는다.

## 서버 보호와 수동 검토의 경계

stage/main: PR 필수, 대화 해결 필수, 삭제·강제 갱신 금지, 우회 계정 없음. main은 merge commit만, stage는 squash와 merge commit을 허용한다. 선형 이력 요구는 켜지 않는다. 저장소에서는 squash와 merge commit을 허용하고 rebase 및 자동 병합은 끈다. 장기 stage 보호를 위해 자동 브랜치 삭제를 끈다.

현재 협업자는 소유자 1명이므로 필수 승인 수는 0이다. 에이전트 교차 검증은 GitHub의 독립 승인 1명으로 계산하지 않는다. 별도 리뷰어 확보 후 승인 1명과 stale approval 해제를 함께 도입한다.

아직 CI가 없으므로 필수 상태 체크는 없다. 이는 검사 통과를 서버가 보장한다는 뜻이 아니다. main의 head가 같은 저장소 stage인지, stage의 merge commit이 main 동기화용인지, 제목 형식과 테스트 증거는 현재 수동 확인한다. 후속 pr-policy 체크로 자동화한다. 기본 브랜치 stage로 인해 GitHub PR의 기본 base가 stage가 된다.

alpha의 서버 규칙은 deletion만 보호한다. alpha PR 병합 금지는 운영 정책과 기존 하네스 훅의 범위이며 서버에서 완전 강제된 상태가 아니다. 기존 훅은 비-alpha 병합까지 보수적으로 차단할 수 있으므로 실제 base를 안전하게 확인하는 보완과 회귀 검증이 필요하다. 차단을 임의 우회하지 않는다.

## 근거와 개정

2026-12-06 사용자 선택: stage 통합 → main 배포. 기존 alpha와 Step.lv.0-HTML-prototype 태그를 보존한다. 이 문서의 새로운 브랜치·메시지·병합 규칙은 이번 PR 프로세스 구성에서 채택했다.

- [GitHub 병합 방식](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github)
- [CI/CD 도입 계획](ci-cd-plan.md)


