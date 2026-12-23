# Git Branch Rules

## 1. Branch Strategy

- GitHub Flow 전략을 사용한다.
- `main` 브랜치를 중심으로 작업 브랜치를 생성하여 개발한다.
- 별도의 `develop`, `release` 브랜치를 운영하지 않는다.
- `main` 브랜치는 개발이 완료된 코드를 통합하고 안정적인 상태를 유지한다.
- 모든 작업 브랜치는 최신 `main` 브랜치를 기준으로 생성한다.

## 2. Branch Naming Convention

### Format

`{type}/{작업명}`

- 영문 소문자를 사용한다.
- 단어 사이는 하이픈(`-`)으로 구분한다.
- 작업 목적을 명확하게 파악할 수 있도록 작성한다.
- 하나의 브랜치에는 하나의 작업 목적을 담는다.

### Types

| Type     | Description                              | Example               |
| -------- | ---------------------------------------- | --------------------- |
| feat     | 신규 기능 개발 및 기존 기능 추가         | feat/order-inbox      |
| fix      | 버그 및 오류 수정                        | fix/order-validation  |
| style    | UI 및 디자인 스타일 수정                 | style/inbox-layout    |
| refactor | 기능 변경 없는 코드 구조 개선            | refactor/api-client   |
| chore    | 개발 환경 설정, 패키지 관리 및 기타 작업 | chore/project-setup   |
| docs     | 문서 작성 및 수정                        | docs/readme           |
| test     | 테스트 코드 추가 및 수정                 | test/order-validation |
| perf     | 성능 개선                                | perf/table-rendering  |

### Examples

- `feat/order-review`
- `feat/email-integration`
- `fix/container-validation`
- `style/sidebar`
- `refactor/order-service`
- `chore/eslint-config`
- `docs/project-guide`
- `test/order-validation`
- `perf/table-rendering`

## 3. Branch Workflow

1. 최신 `main` 브랜치를 로컬에 반영한다.
2. 작업 목적에 맞는 브랜치를 생성한다.
3. 담당 기능 개발 및 자체 테스트를 진행한다.
4. 작업 내용을 Commit 및 Push한다.
5. `main` 브랜치를 대상으로 Pull Request(PR)를 생성한다.
6. 코드 리뷰를 진행하고 필요한 수정 사항을 반영한다.
7. 코드 리뷰 승인 및 충돌 여부 확인 후 `main` 브랜치에 Merge한다.
8. Merge가 완료된 작업 브랜치를 삭제한다.

## 4. Branch Management

- `main` 브랜치에 직접 Push하지 않는다.
- 모든 작업은 별도의 작업 브랜치에서 진행한다.
- 하나의 브랜치에서는 하나의 작업 목적을 기준으로 개발한다.
- 현재 작업과 관련 없는 변경 사항을 동일한 브랜치에 포함하지 않는다.
- 새로운 작업 브랜치를 생성하기 전 최신 `main` 브랜치를 반영한다.
- 모든 코드는 PR을 통해 `main` 브랜치에 병합한다.
- PR은 최소 1명 이상의 코드 리뷰 및 승인을 받은 후 병합한다.
- 병합 전 코드 충돌 및 빌드 오류 여부를 확인한다.
- 병합이 완료된 작업 브랜치는 삭제한다.

## 5. Merge Strategy

- PR 병합 시 Squash Merge 방식을 사용한다.
- 작업 브랜치에서 발생한 여러 커밋을 하나의 커밋으로 통합한다.
- `main` 브랜치의 커밋 이력을 작업 단위로 관리한다.
- Squash Merge 시 커밋 메시지는 프로젝트 커밋 컨벤션을 준수한다.
- 코드 리뷰 승인 및 충돌 해결이 완료되지 않은 PR은 병합하지 않는다.

## 6. Conflict Resolution

- 코드 충돌은 해당 작업 브랜치에서 해결한다.
- 다른 팀원의 작업 내용과 충돌하는 경우 해당 팀원과 소통한 후 수정한다.
- 기존 코드의 변경 의도를 파악하지 않은 상태에서 임의로 충돌을 해결하지 않는다.
- 충돌 해결 후 정상 동작 여부를 확인한다.
- 충돌이 해결되지 않은 상태에서는 병합하지 않는다.

## 7. AI Agent Behavior

- 작업 시작 전 현재 브랜치 및 작업 트리 상태를 확인한다.
- 사용자가 요청한 작업 범위 내에서 변경 사항을 관리한다.
- 브랜치 생성 시 프로젝트 브랜치 네이밍 컨벤션을 준수한다.
- 커밋 및 PR 작성 시 프로젝트 개발 컨벤션을 준수한다.
- 명시적인 요청 없이 브랜치를 생성, 전환 또는 삭제하지 않는다.
- 명시적인 요청 없이 Commit, Push, PR 생성, Merge를 수행하지 않는다.
- 사용자의 기존 변경 사항을 임의로 삭제하거나 덮어쓰지 않는다.
- Force Push, Hard Reset 등 기존 작업 이력을 손상시킬 수 있는 명령을 임의로 실행하지 않는다.
- 코드 충돌 발생 시 임의로 기존 코드를 제거하지 않고 사용자에게 상황을 전달한다.
- Git 작업 수행 후 변경 사항 및 작업 결과를 전달한다.
- 실행하지 않은 Git 작업이나 검증을 완료했다고 보고하지 않는다.
