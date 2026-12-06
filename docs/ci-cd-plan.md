# CI/CD 도입 계획과 교차 검증

작성: 2026-12-06 · 대상: a11y-color-palette · 상태: 계획 검토, 파이프라인 미구현

## 요약

Git 담당 독립 검토와 슈퍼바이저 검토는 GitHub Actions 검사·빌드 → GitHub Pages 게시에 합의했다. stage는 통합, main은 배포 기준이다. 지금은 PR 프로세스만 구성하며 workflow·Pages 환경·실제 배포는 활성화하지 않는다.

## 현재 조건

구성 전 원격 확인: alpha만 존재, workflow 0개, has_pages=false, Pages API 404, 소유자 단독 운영. 구성 후 stage/main을 신설하고 기본 브랜치를 stage로 변경했다. CI/CD 미구현 상태는 동일하다. 로컬은 HTML 두 개와 README, 별도 작업 브랜치의 Prettier 설정이 있다. package.json/lockfile/lint/build 계약이 없다. 스택은 미정이다. 현재 Prettier는 4칸·JS semi false·Markdown 제외이며 과거 중간안을 재채택하지 않는다.

## 실행 순서

1. 코드 품질 담당이 스택, 런타임/패키지 관리자 버전, lockfile, 설치·포맷·lint·test·build 명령, 정적 출력 디렉터리를 확정한다. npm ci 등의 명령은 현재 실행 가능하다고 간주하지 않는다. Prettier 버전과 기존 HTML 포맷 기준선을 먼저 정한다.
2. PR 정책 체크를 도입한다. stage/main 대상 pull_request의 opened/synchronize/reopened/edited/ready_for_review에서 실행한다. main은 같은 저장소 stage만 허용하고 alpha 대상은 운영 금지 정책을 유지한다. PR 입력은 실행 코드에 직접 삽입하지 않는다. fork의 stage라는 이름만으로 통과시키지 않는다.
3. CI를 stage/main PR 및 push에서 실행한다. 정책·포맷·lint·필요한 기능 회귀·빌드를 구분하고 최종 ci-gate가 always()와 needs 결과로 실패/취소/부적절한 skip을 실패 처리하도록 한다. 필수 워크플로 자체에는 paths 필터를 걸지 않는다. PR 권한은 contents: read, secret 없음. pull_request_target에서 PR 코드를 실행하지 않는다.
4. 실제 PR 성공과 의도적 실패 시나리오, main에 잘못된 head/fork를 보내는 경우, stale SHA 갱신을 검증한 뒤 고정된 check 이름을 필수 체크에 등록한다. 먼저 체크를 등록해 병합을 막지 않는다. Actions가 fork 저장소에서 실제 활성화 가능한지도 확인한다.
5. Pages source를 workflow로 설정하고 github-pages 환경의 배포 허용 브랜치를 정확히 main으로 제한한다. main push에서 품질 검사 → 정적 빌드 → 같은 SHA artifact 업로드 → needs로 연결한 배포 → 스모크 검사를 수행한다. 배포 job에만 pages: write/id-token: write를 부여하고 PAT를 CI secret으로 복사하지 않는다. action은 검증된 전체 commit SHA로 고정한다.
6. 운영 배포 concurrency를 직렬화하고 진행 중인 배포를 무조건 취소하지 않는다. 배포 SHA/run URL/artifact 식별자와 스모크 결과를 기록한다. PR/stage는 운영 배포하지 않는다. 수동 배포를 제공한다면 main ref와 동일 검증 절차를 강제한다.

## 완료 기준

- PR 실패가 병합을 막고 정상 PR만 통과한다. 에이전트 검토와 별도 GitHub 승인을 혼동하지 않는다.
- main 승격은 merge commit, 승격 후 main → stage 동기화도 merge commit으로 검증한다. 장기 브랜치 squash로 생기는 반복 이력 문제를 피한다.
- 정적 산출물만 업로드한다. 저장소 전체나 관리 문서/자격 증명을 배포하지 않는다.
- `/a11y-color-palette/` base 경로와 진입 페이지를 확정한다. 현재 index.html이 없으므로 루트에서 두 도구에 접근할 방식을 정한다. 링크·정적 자산 HTTP 응답, 두 도구 진입, 주요 동작을 스모크 검사한다.
- 이관 시 색 계산, 저장 키, 내보내기 형식, 키보드/포커스 회귀를 검증한다. 문서만 변경하는 PR에 불필요한 앱 테스트를 추가하지 않는다.
- 배포 실패는 이전 정상 artifact가 남아 있으면 동일 검증된 artifact 재배포, 아니면 stage의 복구/revert PR → main 승격 → 재검사·재배포로 복구한다. alpha나 프로토타입 태그를 이동하지 않는다. 변경된 빌드 환경에서 재빌드한 결과를 원래 artifact와 동일하다고 주장하지 않는다.

## 교차 검증 결과

Git 담당이 역할·기존 정책·계획·훅 문서·Prettier를 읽기 전용으로 검토했다. 슈퍼바이저는 GitHub API와 공식 문서를 확인했다.

| 발견 | 반영 |
|---|---|
| 통합/배포 브랜치 미정 | 사용자에게 확인하여 stage/main 분리 채택 |
| alpha 서버 deletion은 병합 차단이 아님 | 서버 보호와 운영 정책을 구분 |
| 훅이 비-alpha 병합도 차단할 수 있음 | base 판별 보완·회귀 검증을 후속 작업으로 명시 |
| 단독 계정 승인 1명은 교착 | 초기 승인 0명, 별도 리뷰어 확보 후 강화 |
| 존재하지 않는 CI required는 교착 | 구현·성공/실패 검증 후 필수 등록 |
| 패키지/명령/포맷 기준선 미정 | 실제 품질 계약 확정 후 CI 구현 |
| Pages 보안·진입 경로·복구 누락 위험 | 최소 권한, main 환경 제한, base/index와 rollback 기준 추가 |

생성 스크립트 확인을 선행 조건으로 복원하지 않으며 상세 SEO 검토는 보류 상태를 유지한다.

## 근거와 후속

코드 품질 담당: 빌드/검사 계약. Git 담당: 훅 보완과 CI/CD 구현·검증. 다음 구현의 필수 입력은 스택·설치/검사/빌드 명령·출력 폴더·진입 페이지이다.

- [PR 운영 프로세스](pr-process.md)
- [GitHub Pages 사용자 정의 workflow](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
- [필수 체크 문제 해결](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks)
- [병합 방식과 장기 브랜치 squash의 제약](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github)

