# TigerBox Web

TigerBox는 기업 실무자를 위한 AI 기반 통합 오더 관리 시스템입니다. 이 저장소는 앱SOL루트 팀이 개발하는 React·TypeScript 프론트엔드입니다. Vite로 개발 서버와 빌드를 실행하며, React Router, Tailwind CSS, TanStack Query를 사용합니다.

## 로컬에서 실행

Node.js `22.19.0`과 pnpm `11.25.0`을 사용합니다. 비공개 저장소에 접근할 수 있는 계정과 nvm이 필요합니다.

```bash
git clone https://github.com/SOL-TigerBox/tigerbox-web.git
cd tigerbox-web
nvm install
nvm use
```

`pnpm -v`로 `11.25.0`인지 확인합니다. 해당 버전이 필요하면 `npm install --global pnpm@11.25.0`으로 설치합니다.

```bash
pnpm install --frozen-lockfile
pnpm dev
```

터미널에 표시된 주소를 열어 `TigerBox` 화면을 확인합니다.

## 코드 검사

| 명령                           | 동작                                 |
| ------------------------------ | ------------------------------------ |
| `pnpm lint`                    | ESLint 검사                          |
| `pnpm exec tsc -b`             | TypeScript 타입 검사                 |
| `pnpm exec prettier --check .` | 저장소 전체 포맷 검사                |
| `pnpm build`                   | TypeScript 검사와 Vite 프로덕션 빌드 |
| `pnpm preview`                 | 빌드 결과를 로컬에서 확인            |

## 팀 작업 방식

최신 `main`에서 작업 브랜치를 만들고, 검증을 마친 뒤 `main`으로 PR을 엽니다. PR은 팀원 1명 이상의 승인을 받은 뒤 Squash Merge합니다.

- [개발 컨벤션과 PR 작성 규칙](docs/development-conventions.md)
- [GitHub Flow](docs/git-workflow.md)
- [프론트엔드 폴더 구조](docs/frontend-structure.md)
- [Codex 작업 가이드](AGENTS.md)
