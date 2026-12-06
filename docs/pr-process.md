# PR 운영 프로세스

작성·개정: 2026-12-06 · albrechwitz/a11y-color-palette

## 역할과 책임

| 담당 | 책임 | 책임의 경계 |
|---|---|---|
| Git 담당 | 작업 브랜치·커밋·PR 작성, 검사 결과 수집, 리뷰 요청, 승인 확인 후 병합 실행·결과 기록 | 자신의 PR을 단독 승인하지 않는다 |
| 코드 품질 담당 | 변경에 필요한 검사 계약과 포맷·린트·테스트 등 품질 근거 제공 | 최종 PR 리뷰·승인·병합 책임은 없다 |
| 슈퍼바이저 | diff·사용자 지시 준수·품질 근거·위험·복구를 종합 리뷰하고 승인 또는 수정 요청 | CI 성공이나 Git 담당의 확인을 승인으로 간주하지 않는다 |
| 사용자 | 범위 밖 정책·제품 선택 등 별도 결정이 필요한 사항 판단 | 일상 PR마다 사용자 재승인을 요구하지 않는다 |

슈퍼바이저가 직접 작성한 정책 변경은 Git 담당의 독립 검토를 받으며, 검토 의견을 해결한 뒤 슈퍼바이저가 근거와 함께 최종 판단한다. 이는 같은 계정 안에서의 운영상 책임 분리이며 별도 GitHub 사용자 승인과 다르다.

## 브랜치와 병합 방식

- 기본·통합 브랜치: stage. 작업 브랜치는 최신 stage에서 분기한다.
- feat/*, fix/*, docs/*, chore/* → stage: squash. PR 제목은 `type(scope): 변경 내용`.
- 같은 저장소 stage → main: merge commit. 제목은 `chore(release): stage 승격`.
- 필요한 main → stage 동기화: merge commit. 매 승격 직후 왕복 PR을 의무화하지 않는다.
- alpha: PR 병합·삭제 금지. 기존 프로토타입 태그를 이동하지 않는다.
- 긴급 수정·revert도 작업 → stage → main 경로를 따른다. 장기 브랜치 간 squash/rebase와 직접 push는 사용하지 않는다.
- 초기 main/stage 생성은 1회 부트스트랩이었다. 초기 커밋에는 PR·CI/CD 계획 문서와 PR 템플릿만 추가했다. 로컬 미전송 Prettier 커밋은 별개다.

## 리뷰·승인·병합 절차

1. Git 담당은 Draft PR에 목적, 변경 범위, 검사 결과, 미실행 이유, 복구 방법을 적는다.
2. 코드 품질 담당은 필요한 검사와 결과를 제공한다. 문서만 바뀌면 앱 테스트 생략 사유를 명시한다. 없는 lint/build/CI를 성공으로 기록하지 않는다.
3. 슈퍼바이저는 실제 diff 및 검증 근거를 검토하고 승인 또는 수정 요청을 기록한다. Git 담당의 교차 검토는 이 판단의 근거다.
4. 승인은 repo·PR 번호·base ref/SHA·head ref/SHA·병합 방식·검증 근거·판정·승인 주체·시각에 결부한다. 승인 기록을 PR에도 남긴다. 실행기에 전달하는 로컬 승인 JSON의 유효기간은 24시간이며 만료 시 재검토한다. 철회·수정 요청 시 Git 담당은 해당 승인 파일을 사용하지 않도록 폐기하고 새 판단을 요청한다. 단순 체크박스/Ready/라벨은 승인 증거가 아니다.
5. head/base SHA, 대상 브랜치, 병합 방식, 검사 결과가 바뀌거나 새로운 미해결 의견이 생기면 재검토한다. 이전 승인 파일을 편집해 최신 SHA로 바꾸는 것으로 재승인을 대신하지 않는다.
6. Git 담당은 병합 직전 실제 API 상태(open/non-draft, base/head, 충돌, 미해결 의견/변경 요청, 검증 결과)를 재조회한다. 실행기는 reviewThreads와 CHANGES_REQUESTED를 검사하며 일반 PR 댓글의 새 이의 제기 의미는 자동 해석하지 않으므로 슈퍼바이저와 Git 담당이 댓글도 직접 읽는다. 승인된 head SHA를 merge API의 sha로 전달한다. 서버 규칙 실패나 불명 상태는 중단하고 원인을 해결한다. 보호 규칙을 끄거나 우회하지 않는다.
7. 병합 SHA·사용 방식·승인 근거를 기록한다. main 승격 승인은 해당 후보의 배포 승인도 포함하되 배포 영향과 복구 근거를 명시한다. CD가 구축되기 전 main 병합만으로 배포가 일어나지는 않는다.

## 현재 설정과 강제 범위

stage/main에는 PR·대화 해결 필수, 삭제·강제 갱신 금지, 우회 계정 없음이 적용된다. main은 merge commit, stage는 squash/merge 허용이다. 자동 병합·rebase·자동 브랜치 삭제는 꺼 둔다. 새 커밋이 올라오면 기존 GitHub 리뷰 승인을 해제하도록 설정한다.

협업자는 같은 GitHub 계정 1개이므로 필수 승인 수 0을 유지한다. `CODEOWNERS`에 자기 계정을 넣거나 같은 계정 코멘트·체크를 추가해도 독립 승인 강제가 되지 않는다. 별도 리뷰어/권한 분리된 App 도입은 후속 정책 결정이며 이번 작업에서 계정·토큰 권한을 확대하지 않는다.

현재 CI와 required status check는 없다. 현재 안전 병합 실행기는 명시적으로 승인된 문서-only 변경만 처리한다. 그 밖의 변경과 필수 체크가 생긴 경우에는 지원을 구현·검증할 때까지 중단한다. 실행기 면제 경로는 `docs/**/*.md`와 `.github/pull_request_template.md`로 한정하며 변경 경로·검토 근거를 확인한다. 숨은 GitHub CODEOWNERS 등 정책 파일은 포함하지 않는다.

프로젝트 관리 영역의 `automation/git/merge-approved-pr.ps1`을 Git 담당의 공식 병합 경로로 사용한다. 기존 raw gh/REST 차단 훅을 끄지 않는다. 실행기는 실제 원격 상태를 확인하며 호출자가 제공한 base 문자열만 신뢰하지 않는다. 하네스 훅의 신뢰/로딩을 완료했다고 주장하지 않는다.

이 실행기는 계정 권한을 분리하는 보안 경계가 아니다. 같은 계정 사용자가 파일을 위조하거나 GitHub UI로 직접 병합하는 것을 막지 못한다. head SHA는 API가 비교하지만 base SHA와 승인 증거는 원자적 비교가 아니므로 직전 재조회 후에도 경합 가능성이 남는다. 향후 strict 필수 체크로 보강한다.

## CI/CD 연결 조건

품질 근거 + 최신 필수 CI 성공 + 슈퍼바이저 승인 + 미해결 의견 없음 + 병합 직전 SHA 일치가 모두 필요하다. CI 성공은 승인 자체가 아니다. 미구현 CI는 문서-only 면제 외 일반 변경의 통과 근거가 아니다.

main에서는 실제 병합 커밋을 다시 검사·빌드하고 그 산출물만 main 전용 환경으로 배포한다. 실패/취소/누락 검사는 배포를 막는다. 배포 후 URL·SHA·run·스모크·복구 결과는 Git 담당이 보고하고 슈퍼바이저가 확인한다. [상세 CI/CD 계획](ci-cd-plan.md).

## 근거

- [GitHub PR 병합 API](https://docs.github.com/en/rest/pulls/pulls#merge-a-pull-request)
- [보호 브랜치의 리뷰와 체크](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)


