# chapter09

## 1. 프로젝트 초기 설정

기존 Vite 기반 UMCine 프로젝트를 유지하면서 Next.js로 마이그레이션하기 위해 레포지토리 최상위에 `umcine-next` 프로젝트를 생성하였다.

### 프로젝트 폴더 구조

```
11th_PE_Web_JS_Practice_Mission/
├── umcine/
├── nextjs-example/
└── umcine-next/
    ├── app/
    ├── public/
    ├── src/
    │   ├── api/
    │   ├── assets/
    │   ├── components/
    │   ├── config/
    │   ├── data/
    │   ├── hooks/
    │   ├── screens/
    │   ├── stores/
    │   ├── types/
    │   └── utils/
    └── package.json
```

- 기존 프로젝트에서 사용하던 TanStack Query, Zustand, ky 등의 라이브러리를 설치하였다.
- 기존 컴포넌트, API, 훅, 스토어 및 이미지 리소스를 이전하였다.
- 기존 `pages` 폴더는 Next.js의 Pages Router와 구분하기 위해 `screens`로 변경하였다.
- TanStack Router 전용 `routes` 폴더와 `routeTree.gen.ts`는 이전하지 않았다.

## 2. 공통 환경 설정

### 2-1. 환경 변수 변경

**수정 파일: `src/config/env.ts`, `.env.local`**

Vite에서 사용하던 환경 변수 접근 방식을 Next.js 환경에 맞게 변경하였다.

| 기존 | 변경 |
| --- | --- |
| `VITE_TMDB_API_BASE_URL` | `NEXT_PUBLIC_TMDB_API_BASE_URL` |
| `VITE_TMDB_ACCESS_TOKEN` | `NEXT_PUBLIC_TMDB_ACCESS_TOKEN` |
| `VITE_API_BASE_URL` | `NEXT_PUBLIC_API_BASE_URL` |
| `import.meta.env` | `process.env` |

```tsx
const tmdbApiBaseUrl = process.env.NEXT_PUBLIC_TMDB_API_BASE_URL;
const tmdbAccessToken = process.env.NEXT_PUBLIC_TMDB_ACCESS_TOKEN;
```

### 2-2. 공통 레이아웃 설정

**수정 파일: `app/layout.tsx`**

기존 TanStack Router의 `__root.tsx`에서 관리하던 공통 레이아웃을 Next.js의 `layout.tsx`로 이전하였다.

기존 `Outlet` 대신 `children`을 사용하여 하위 페이지를 렌더링하도록 변경하였다.

```tsx
<body>
  <Providers>
    <Suspense fallback={<div className="h-[91px] bg-white" />}>
      <Header />
    </Suspense>
    {children}
  </Providers>
</body>
```

### 2-3. TanStack Query 설정

**생성 파일: `app/providers.tsx`**

기존 `main.tsx`에서 관리하던 QueryClientProvider와 ReactQueryDevtools 설정을 별도의 Client Component로 분리하였다.

기존 `staleTime` 설정을 유지하였다.

```tsx
const [queryClient] = useState(
  () =>
    new QueryClient({
      defaultOptions: {
        queries: {
          staleTime: ONE_MINUTE,
        },
      },
    }),
);
```

### 2-4. Header 수정

**수정 파일: `src/components/layout/header.tsx`**

TanStack Router 전용 API를 Next.js 전용 API로 변경하였다.

| 기존 | 변경 |
| --- | --- |
| `Link` from `@tanstack/react-router` | `Link` from `next/link` |
| `useRouterState()` | `usePathname()` |
| `Link to` | `Link href` |
| `activeProps`, `inactiveProps` | 현재 경로에 따른 조건부 스타일 적용 |

```tsx
const pathname = usePathname();

const isMoviePage =
  pathname === "/" || pathname.startsWith("/movies/");
const isSearchPage = pathname === "/search";
```

현재 URL을 기반으로 선택된 메뉴의 스타일을 적용하도록 변경하였다.

### 2-5. Zustand 및 브라우저 API 처리

**수정 파일**

- `src/stores/auth-store.ts`
- `src/stores/bookmark-store.ts`
- `src/utils/bookmark-storage.ts`
- `app/providers.tsx`

Zustand의 저장 상태가 서버 렌더링 과정에서 자동으로 복원되지 않도록 `skipHydration` 옵션을 추가하였다.

```tsx
skipHydration: true,
```

`providers.tsx`에서 `useEffect()`를 사용하여 브라우저에서 로그인 및 북마크 상태를 복원하도록 구현하였다.

```tsx
useEffect(() => {
  void useAuthStore.persist.rehydrate();
  void useBookmarkStore.persist.rehydrate();
}, []);
```

또한 `localStorage`에 직접 접근하는 코드에 실행 환경을 확인하는 조건을 추가하였다.

```tsx
if (typeof window === "undefined") {
  return [];
}
```

## 3. 페이지 마이그레이션

### 3-1. 영화 목록 페이지

**생성 및 수정 파일**

- `app/page.tsx`
- `src/screens/movies/movie-list-page.tsx`
- `src/components/movies/movie-card.tsx`
- `src/components/movies/bookmark-button.tsx`

기존 영화 목록 페이지를 Next.js의 루트 페이지에 연결하였다.

```tsx
import { MovieListPage } from "../src/screens/movies/movie-list-page";

export default function Home() {
  return <MovieListPage />;
}
```

영화 목록 컴포넌트는 상태 관리와 React Query를 사용하므로 `"use client"`를 추가하였다.

영화 카드의 상세 페이지 이동 방식도 변경하였다.

```tsx
// 기존
<Link to="/movies/$movieId" params={{ movieId: String(movie.id) }}>

// 변경
<Link href={`/movies/${movie.id}`}>
```

기존 영화 목록 UI 및 페이지네이션 로직은 유지하였다.

**실행 결과**

기존 영화 목록 페이지가 Next.js 환경에서 정상적으로 출력되는 것을 확인하였다.

### 3-2. 검색 페이지

**생성 및 수정 파일**

- `app/search/page.tsx`
- `src/screens/movies/search-page.tsx`

기존 검색 페이지를 Next.js의 `/search` 경로에 연결하였다.

| 기존 | 변경 |
| --- | --- |
| `useSearch()` | `useSearchParams()` |
| `useNavigate()` | `useRouter()` |
| `Link to` | `Link href` |

```tsx
const searchParams = useSearchParams();
const query = searchParams.get("query");
const router = useRouter();
```

검색어에 따라 URL을 변경하도록 검색 요청 로직을 수정하였다.

```tsx
router.push(
  nextQuery
    ? `/search?query=${encodeURIComponent(nextQuery)}`
    : "/search",
);
```

`useSearchParams()`를 사용하는 컴포넌트를 `Suspense`로 감싸도록 구성하였다.

```tsx
export default function Page() {
  return (
    <Suspense fallback={<p>검색 페이지를 불러오는 중...</p>}>
      <SearchPage />
    </Suspense>
  );
}
```

**실행 결과**

검색어에 따른 영화 검색 및 검색 결과 출력이 정상적으로 동작하는 것을 확인하였다.

### 3-3. 영화 상세 페이지

**생성 및 수정 파일**

- `app/movies/[movieId]/page.tsx`
- `src/screens/movies/movie-detail-page.tsx`

Next.js의 동적 라우트를 활용하여 영화 ID에 따른 상세 페이지를 구성하였다.

| 기존 | 변경 |
| --- | --- |
| `routes/movies.$movieId.tsx` | `app/movies/[movieId]/page.tsx` |
| TanStack Router의 `useParams()` | Next.js의 `useParams()` |
| `Link to="/"` | `Link href="/"` |

```tsx
import { useParams } from "next/navigation";

const { movieId: movieIdParam } =
  useParams<{ movieId: string }>();
```

영화 ID를 가져오는 방식을 변경하고 기존 영화 상세 정보 조회 및 UI 로직을 유지하였다.

```tsx
export default function Page() {
  return (
    <Suspense
      fallback={
        <main className="px-20 py-10">
          영화 정보를 불러오는 중...
        </main>
      }
    >
      <MovieDetailPage />
    </Suspense>
  );
}
```

**실행 결과**

영화 ID에 따른 상세 페이지 이동 및 영화 정보 출력이 정상적으로 동작하는 것을 확인하였다.
