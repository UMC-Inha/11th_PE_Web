![스크린샷 2026-11-29 204956.png](images/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202026-11-29%20204956.png)

## Next.js 라우팅

```
<Link href={`/movies/${movie.id}`}>{movie.title}</Link>
```

TanStack Router의 to와 params 대신 href에 이동할 주소를 전달하도록 변경함

```
const router = useRouter();
router.push("/login");
```

useNavigate 대신 Next.js의 useRouter로 페이지를 이동하도록 변경함

```
const { movieId } = useParams<{ movieId: string }>();

const searchParams = useSearchParams();
const query = searchParams.get("query") ?? "";
```

동적 경로에서 영화 번호를 가져오고, 쿼리 문자열에서 검색어를 읽도록 변경함

## 서버·클라이언트 경계

```
"use client";
```

상태·이벤트·React Query를 사용하는 컴포넌트에 선언하고, 페이지와 레이아웃은 Server Component로 유지함

```
<QueryClientProvider client={queryClient}>
  {children}
</QueryClientProvider>
```

별도의 Client Component에서 React Query Provider를 구성하고 루트 레이아웃에 연결함

## 로그인 상태 복원

```
skipHydration: true
```

Zustand가 localStorage의 로그인 정보를 자동으로 복원하지 않도록 설정함

```
useEffect(() => {
  void useAuthStore.persist.rehydrate();
}, []);
```

브라우저에서 마운트된 뒤 저장된 로그인 정보를 복원하도록 처리함

```
if (!hasHydrated) return null;
if (!token) redirect("/login");
```

로그인 정보 복원이 끝난 뒤 토큰이 없으면 로그인 화면으로 이동하도록 처리함

## 환경변수와 스타일 설정

```
process.env.NEXT_PUBLIC_API_BASE_URL
```

Vite의 import.meta.env 대신 Next.js 방식으로 환경변수를 읽도록 변경함

```
export default {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};
```

Tailwind를 Vite 플러그인 대신 PostCSS 플러그인으로 연결함

## 이전 화면 유지

```
placeholderData: keepPreviousData
```

홈·검색 목록에서 새 데이터를 요청하는 동안 이전 결과를 유지하도록 설정함

```
await queryClient.fetchQuery(movieDetailQueryOptions(movieId));
router.push(`/movies/${movieId}`);
```

영화 상세 데이터를 먼저 조회하여 캐시에 저장한 뒤 이동하도록 처리하여 응답 전까지 기존 화면을 유지함