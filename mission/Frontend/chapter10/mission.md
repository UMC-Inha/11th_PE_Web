**최종 배포 주소**: https://umcine-zero.vercel.app

9주차에 만든 `umcine-next/`를 Vercel에 배포하고, 배포 주소에서 기능이 로컬과 같게 동작하는지 확인했다.

### **핵심 설정**

**1. Vercel 프로젝트 설정**

| **항목** | **값** |
| --- | --- |
| 연결한 저장소 | `imtaemin00/11th_PE_Web_JS_Practice_Mission`  |
| Root Directory | `umcine-next` |
| Application Preset | Next.js |
| 운영 브랜치 | `main` |
| Environment Variables | `NEXT_PUBLIC_TMDB_API_BASE_URL`, `NEXT_PUBLIC_TMDB_ACCESS_TOKEN`, `NEXT_PUBLIC_API_BASE_URL` |
- 저장소 최상위에 `umcine/`(Vite)과 `umcine-next/`가 나란히 있어서 Root Directory를 `umcine-next`로 지정했다.
- `.env.local`은 `.gitignore`(`.env*`)로 GitHub에 올라가지 않아서, 같은 값을 Vercel에 직접 등록했다. 값이 없으면 `src/config/env.ts`가 에러를 던져 빌드가 실패한다.

**2. 운영 브랜치 자동 배포 확인**

```tsx
// umcine-next/src/screens/movies/movie-list-page.tsx
<h2 className="mb-6 text-[32px] font-bold">지금 인기 있는 영화</h2>
```

- 홈 제목을 "영화 목록"에서 "지금 인기 있는 영화"로 바꿔 `main`에 push했고, Vercel이 자동으로 새 배포를 만들어 운영 주소에 반영됐다.

**3. 로그인 점검을 위한 CORS 설정 (백엔드)**

```java
// movie/src/main/java/com/umc/movie/config/WebConfig.java
.allowedOrigins(
        "http://localhost:5173",
        "http://localhost:3000",
        "https://umcine-zero.vercel.app"
)
```

- 백엔드는 아직 배포하지 않아서, `NEXT_PUBLIC_API_BASE_URL`을 `http://localhost:8080`으로 두고 내 PC에서 Spring 서버를 실행한 상태로 배포 주소를 열어 점검했다.
- 배포 주소(Origin)가 `https://...vercel.app`으로 바뀌었기 때문에 백엔드 CORS 허용 목록에 이 주소를 추가했다.

---

## **실행 결과**

**1. 홈 영화 목록**

![홈](images/w10_home.png)

- 배포 주소에서 TMDB 인기 영화 목록이 나오고, 바꾼 제목 "지금 인기 있는 영화"가 반영됐다.

**2. 검색**

![검색](images/w10_search.png)

- "둠스데이"로 검색하면 결과가 알맞게 나온다.

**3. 영화 상세**

![상세](images/w10_detail.png)

- 상세 정보, 북마크 버튼, 내 평점 입력 영역이 로컬과 같게 나온다.

**4. 로그인 후 내 정보**

![로그인](images/w10_login.png)

- 배포 주소에서 로그인하자 내 정보(닉네임, 이메일)와 내 북마크 목록을 Spring 서버에서 받아 왔다. 백엔드 CORS에 Vercel 주소를 추가해 배포된 화면과 서버가 연결됐다.