# Development Rules

## 1. General Principles

- 모든 코드 작성 및 수정 시 프로젝트 컨벤션을 준수한다.
- 기존 코드의 구조와 네이밍 일관성을 유지한다.
- 과도한 추상화보다 가독성과 유지보수성을 우선한다.
- 동일한 도메인 및 기능에는 일관된 용어를 사용한다.
- 컨벤션 변경이 필요한 경우 임의로 변경하지 않고 팀원과 논의한다.

## 2. Git Commit Convention

### Format

`{type}: {작업 내용}`

- Type은 영문 소문자로 작성한다.
- 작업 내용은 한글로 작성한다.
- 변경 사항을 명확하고 간결하게 작성한다.
- 하나의 커밋에는 하나의 작업 목적을 담는다.

### Types

| Type     | Description                              |
| -------- | ---------------------------------------- |
| feat     | 신규 기능 개발 및 기존 기능 추가         |
| fix      | 버그 및 오류 수정                        |
| style    | UI 및 디자인 스타일 수정                 |
| refactor | 기능 변경 없는 코드 구조 개선            |
| chore    | 개발 환경 설정, 패키지 관리 및 기타 작업 |
| docs     | 문서 작성 및 수정                        |
| test     | 테스트 코드 추가 및 수정                 |
| perf     | 성능 개선                                |

### Examples

- `feat: 통합 인박스 목록 구현`
- `fix: 오더 필수 항목 검증 오류 수정`
- `style: 사이드바 레이아웃 수정`
- `refactor: API 요청 로직 분리`
- `chore: ESLint 및 Prettier 설정`
- `docs: 프로젝트 실행 방법 추가`
- `test: 오더 데이터 검증 테스트 추가`
- `perf: 오더 목록 렌더링 최적화`

## 3. Pull Request Convention

### Title

커밋 메시지와 동일한 형식을 사용한다.

`{type}: {작업 내용}`

### Body

다음 항목을 포함한다.

- 작업 내용
- 스크린샷 또는 화면 녹화 자료 (UI 변경 시)
- 테스트 및 확인 사항
- 리뷰 요청 사항

### Rules

- 하나의 PR에는 하나의 작업 목적을 담는다.
- 변경 사항과 작업 의도를 명확하게 작성한다.
- PR 생성 전 담당 기능의 정상 동작 여부를 확인한다.
- UI 변경 시 스크린샷 또는 화면 녹화 자료를 첨부한다.
- 코드 리뷰 승인 및 충돌 해결 후 Merge한다.

## 4. Code Review

- 리뷰 요청 전 작성한 코드를 자체 검토한다.
- 가독성, 유지보수성, 오류 가능성을 중점적으로 검토한다.
- 수정 요청 시 이유와 개선 방향을 함께 전달한다.
- 개인적인 스타일보다 프로젝트 컨벤션을 우선한다.
- 필수 수정 사항과 단순 개선 제안을 구분한다.
- 의견 차이는 상호 논의를 통해 해결한다.

## 5. Code Naming Convention

| Target           | Convention            | Example       |
| ---------------- | --------------------- | ------------- |
| Variable         | camelCase             | orderList     |
| Function         | camelCase             | getOrderList  |
| Global Constant  | UPPER_SNAKE_CASE      | MAX_FILE_SIZE |
| React Component  | PascalCase            | OrderCard     |
| Type / Interface | PascalCase            | OrderResponse |
| Enum             | PascalCase            | OrderStatus   |
| Custom Hook      | use + PascalCase      | useOrderList  |
| Boolean          | is / has / can prefix | isLoading     |
| Event Handler    | handle + PascalCase   | handleSubmit  |
| Event Props      | on + PascalCase       | onSubmit      |

### Rules

- 변수와 함수의 역할이 명확하게 드러나는 이름을 사용한다.
- 의미를 파악하기 어려운 축약어를 지양한다.
- 함수명은 동작을 나타내는 동사로 시작하는 것을 권장한다.
- Boolean 변수는 참과 거짓의 의미가 명확하도록 작성한다.

## 6. File and Directory Naming

| Target       | Convention | Example           |
| ------------ | ---------- | ----------------- |
| Component    | PascalCase | OrderCard.tsx     |
| Page         | PascalCase | InboxPage.tsx     |
| Custom Hook  | camelCase  | useOrderList.ts   |
| Utility      | camelCase  | formatDate.ts     |
| API          | camelCase  | orderApi.ts       |
| Type         | camelCase  | orderTypes.ts     |
| Constant     | camelCase  | orderConstants.ts |
| Store        | camelCase  | orderStore.ts     |
| Directory    | kebab-case | order-review      |
| Static Asset | kebab-case | empty-inbox.svg   |

## 7. TypeScript and Code Quality

- TypeScript를 사용한다.
- 불필요한 `any` 타입 사용을 지양한다.
- 사용하지 않는 변수, 함수, import를 제거한다.
- 중복 로직은 필요에 따라 공통 함수 또는 모듈로 분리한다.
- 의미를 파악하기 어려운 하드코딩 값은 상수로 관리한다.
- 불필요한 주석 및 디버깅용 로그를 제거한다.
- 복잡한 비즈니스 로직은 필요한 경우 작성 의도와 이유를 주석으로 남긴다.
- 과도한 추상화를 지양한다.

## 8. React

- 함수형 컴포넌트를 사용한다.
- 컴포넌트의 역할과 책임을 명확하게 유지한다.
- 반복적으로 사용되는 UI는 공통 컴포넌트로 분리한다.
- 재사용이 필요한 상태 및 로직은 Custom Hook으로 분리한다.
- 불필요한 전역 상태 사용을 지양한다.
- 서버 상태와 클라이언트 상태를 구분하여 관리한다.
- 명확한 필요성 없이 `useMemo`, `useCallback`, `React.memo`를 남용하지 않는다.

## 9. Formatting and Linting

ESLint와 Prettier를 사용한다.

| Option         | Value |
| -------------- | ----- |
| tabWidth       | 2     |
| useTabs        | false |
| semi           | true  |
| singleQuote    | true  |
| jsxSingleQuote | false |
| printWidth     | 100   |
| trailingComma  | all   |
| Final Newline  | true  |

### Rules

- 프로젝트에 설정된 ESLint 및 Prettier 설정을 준수한다.
- 저장 시 자동 포맷팅 적용을 권장한다.
- 개인적인 포맷팅 설정으로 인한 불필요한 변경을 지양한다.
- PR 생성 전 Lint, TypeScript 타입 검사 및 Build 오류 여부를 확인한다.

## 10. Environment Variables and Security

- API Key, 비밀번호 등 민감한 정보를 소스 코드에 하드코딩하지 않는다.
- 민감한 정보가 포함된 `.env` 파일을 Git에 등록하지 않는다.
- 필요한 환경 변수의 항목은 `.env.example`을 통해 공유한다.
- 실제 기업 데이터 및 개인정보가 포함된 파일을 임의로 GitHub에 등록하지 않는다.
- 프론트엔드 환경 변수에 비밀 키를 저장하지 않는다.

## 11. Package Management

- 패키지 매니저는 `pnpm`을 사용한다.
- `npm`, `yarn` 등 다른 패키지 매니저를 혼용하지 않는다.
- `pnpm-lock.yaml`을 Git에 포함하여 관리한다.
- 새로운 라이브러리 도입 시 사용 목적과 필요성을 팀원에게 공유한다.
- 동일한 역할을 수행하는 라이브러리의 중복 설치를 지양한다.
- 팀에서 지정한 Node.js 및 pnpm 버전을 사용한다.

## 12. AI Agent Behavior

- 사용자가 요청한 작업 범위 내에서 코드를 수정한다.
- 기존 코드와 프로젝트 설정을 먼저 확인한다.
- 확정되지 않은 요구사항이나 비즈니스 규칙을 임의로 생성하지 않는다.
- 컨벤션 및 프로젝트 설정을 임의로 변경하지 않는다.
- 새로운 라이브러리가 필요한 경우 도입 이유를 설명한다.
- 관련 없는 파일이나 기능을 불필요하게 수정하지 않는다.
- 실행하지 않은 테스트나 검증 작업을 완료했다고 보고하지 않는다.
- 작업 완료 후 주요 변경 사항과 검증 결과를 전달한다.
- 명시적인 요청 없이 Commit, Push, Merge를 수행하지 않는다.
