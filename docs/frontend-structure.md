# TigerBox 프론트엔드 폴더 구조

## 폴더별 역할

| 위치                   | 역할                                                                                                                |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `src/main.tsx`         | React 앱을 실행하고 앱 전체 Provider를 연결한다.                                                                    |
| `src/index.css`        | Tailwind 진입점과 공통 스타일을 관리한다. 디자인에서 확정한 색상과 타이포그래피는 Tailwind `@theme`에 정의한다.     |
| `src/app/`             | 앱 전체 구성을 관리한다. `router.ts`에 URL과 화면을 연결하고 `query-client.ts`에서 공유 쿼리 클라이언트를 생성한다. |
| `src/pages/<페이지>/`  | 라우터에 연결되는 화면과 페이지 전용 UI를 둔다. 화면에 필요한 기능을 조합한다.                                      |
| `src/features/<기능>/` | 한 업무 기능에 속한 UI, 훅, API 요청 함수, 타입을 함께 둔다.                                                        |
| `src/shared/`          | 업무 기능에 의존하지 않고 여러 곳에서 쓰는 코드를 둔다. 공통 UI는 `ui/`, 범용 함수는 `utils/`에 둔다.               |

## 파일 배치 기준

- 페이지 전용 UI는 페이지 폴더에 둔다. 예를 들어 메인 화면의 `MainHeader.tsx`는 `pages/main/`에 둔다.
- 여러 페이지에서 같은 업무 기능이 필요하면 그 기능을 가져다 쓴다. 메인 페이지와 오더 페이지가 공유하는 `OrderList`는 `features/order-list/`에 두고, 오더 데이터에 의존하지 않는 범용 `Table`은 `shared/ui/`에 둔다.
- API 요청 함수는 해당 기능의 `api/`에 두고, 쿼리 키와 TanStack Query 훅은 같은 기능의 `hooks/`에서 관리한다. 공통 HTTP 처리가 필요해지면 `shared/api/`에 둔다.
- 기능에 파일이 적을 때는 기능 폴더에 바로 둔다. 파일이 늘어 역할별로 구분할 필요가 있을 때 `components/`, `hooks/`, `api/`를 만든다.

## Import 방향

`app → pages → features → shared`

- 왼쪽에 있는 폴더에서 오른쪽에 있는 폴더의 코드를 가져온다. `pages`에서 `shared/ui/Button`을 바로 가져와도 된다.
- 서로 다른 기능을 한 화면에서 조합하는 작업은 `pages/`에서 맡는다.

## 배치 예시

아래 경로는 첫 화면과 기능을 구현할 때의 예시다. 폴더는 실제 파일을 추가할 때 만든다. 파일과 폴더 이름은 [개발 컨벤션](development-conventions.md)의 명명 규칙을 따른다.

```text
src/
├── pages/main/
│   ├── MainPage.tsx
│   └── MainHeader.tsx
├── features/order-list/
│   ├── components/OrderList.tsx
│   ├── hooks/useOrderList.ts
│   ├── api/orderApi.ts
│   └── orderTypes.ts
└── shared/
    ├── ui/Button.tsx
    └── utils/formatDate.ts
```
