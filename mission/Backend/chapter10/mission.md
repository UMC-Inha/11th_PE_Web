**배포된 API 주소**: http://16.178.128.161:8080 (Swagger: `/swagger-ui/index.html`)

9주차 테스트를 통과한 영화 평점 서버를 JAR로 빌드해 EC2에서 실행하고, RDS(MySQL)에 연결했다. 배포 주소에서 회원가입, 로그인, 토큰이 필요한 조회, 평점·북마크 등록을 확인했다.

| **구분** | **값** |
| --- | --- |
| 리전 | 아시아 태평양(시드니) `ap-southeast-2` |
| EC2 | `umc-movie-server`, t3.micro, Amazon Linux 2023, JDK 21 (Corretto) |
| RDS | `umc-movie-db`, db.t4g.micro, MySQL 8.4.13, DB `umc_movie`, 퍼블릭 액세스 아니요 |
| 보안 그룹 | EC2: 22 내 IP, 8080 0.0.0.0/0 / RDS: 3306 EC2 보안 그룹만 |
| 실행 프로필 | `SPRING_PROFILES_ACTIVE=prod` (`ddl-auto: validate`) |
- 새 계정의 무료 플랜에서는 서울 리전을 쓸 수 없어서 EC2와 RDS를 모두 시드니에 만들었다.
- DB 암호와 JWT 서명 키는 코드에 넣지 않고 EC2에서 `read -s`, `openssl rand`로 환경 변수에 넣었다.

---

## **실행 결과**

**1. 배포 전 테스트 통과**

![테스트](images/build_success.png)

- 9주차 단위·통합 테스트가 모두 통과한 상태에서 배포를 시작했다.

**2. 빌드 결과**

![빌드](images/jar_building.png)

- `.\gradlew.bat build`로 테스트를 포함해 빌드했고, `-plain`이 아닌 `movie-0.0.1-SNAPSHOT.jar`를 EC2로 보냈다.

**3. EC2 실행 상태**

![실행](images/ec2_running.png)

- 인스턴스 상태 실행 중, 상태 검사 3/3 통과.

**4. EC2 보안 그룹**

![ec2 보안그룹](images/ec2_security.png)

- 8080은 0.0.0.0/0(인터넷 전체), 22(SSH)는 내 IP만 허용했다.

**5. EC2에 JDK 21 설치**

![jdk](images/ec2_java_version.png)

- 빌드와 같은 메이저 버전인 JDK 21과 MySQL 클라이언트(MariaDB 10.5)를 설치했다.

**6. RDS 사용 가능**

![rds](images/rds_available.png)

- `umc-movie-db`가 사용 가능 상태다.

**7. RDS 보안 그룹**

![rds 보안그룹](images/rds_security.png)

- RDS 보안 그룹 `rds-ec2-1`의 소스가 IP가 아니라 EC2 보안 그룹이라서, 우리 EC2만 3306에 접속할 수 있다.

**8. RDS 테이블**

![rds 테이블](images/rds_table.png)

- EC2 안에서 스키마 SQL을 실행해 `favorite`, `member`, `rating` 테이블을 만들었다.

**9. EC2에서 서버 실행**

![ec2에서 서버 실행](images/ec2_server_start.png)

- prod 프로필로 실행했고, `Database version: 8.4.13`(RDS 연결)과 `Started MovieApplication`이 찍혔다. `nohup`으로 실행해 SSH 창을 닫아도 서버가 유지된다.

**10. 배포 주소의 Swagger**

![swagger](images/ec2_swagger.png)

- 내 PC 브라우저에서 EC2 퍼블릭 IP의 8080으로 Swagger가 열린다.

**11. 회원가입 `POST /members`**

![회원가입](images/api_signup.png)

- 201 `COMMON201`, memberId 1이 RDS에 저장됐다.

**12. 로그인 `POST /auth/login`**

![로그인](images/api_login.png)

- 200 `COMMON200`과 accessToken을 받았다. (토큰은 가림)

**13. 토큰 없이 내 정보 `GET /members/me`**

![토큰x](images/api_me_401.png)

- 401 `AUTH401_2` "로그인이 필요한 요청입니다."

**14. 토큰 넣고 내 정보 `GET /members/me`**

![토큰o](images/api_me_200.png)

- 200 `COMMON200`, 가입한 이메일과 닉네임이 조회된다.

**15. 평점 등록 `POST /ratings`**

![평점 등록](images/api_rating_create.png)

- 201 `COMMON201`, 영화 550에 5점 평점이 저장됐다.

**16. 평점 조회 `GET /members/1/ratings`**

![평점 조회](images/api_rating_list.png)

- 방금 등록한 평점이 목록에 보인다.

**17. 북마크 등록 `POST /favorites`**

![북마크 등록](images/api_favorite_create.png)

- 201 `COMMON201`, 영화 550을 북마크했다.

**18. 북마크 목록 `GET /favorites`**

![북마크 목록](images/api_favorite_list.png)

- 200 `COMMON200`, 등록한 북마크가 목록에 보인다.

---

## **비용 확인과 리소스 정리 계획**

- 무료 플랜(크레딧 $100, 183일)으로 진행해 크레딧 안에서만 쓰이고 카드 결제는 되지 않는다. 업그레이드는 하지 않았다.
- EC2(t3.micro)와 RDS(db.t4g.micro)는 켜져 있는 시간만큼 크레딧이 줄어든다.

| **순서** | **정리할 것** | **방법** |
| --- | --- | --- |
| 1 | EC2 `umc-movie-server` | 중지가 아니라 **종료(Terminate)** → EBS 볼륨도 같이 삭제 |
| 2 | RDS `umc-movie-db` | **삭제**, 최종 스냅샷 만들지 않음, 자동 백업 보존 안 함 |
| 3 | 남은 스냅샷·볼륨 | EC2 볼륨·스냅샷, RDS 스냅샷 목록이 비었는지 확인 |
| 4 | 보안 그룹·키 페어 | `launch-wizard-1`, `ec2-rds-1`, `rds-ec2-1`, 키 페어 `umc-movie-key` 삭제 |
| 5 | 청구 확인 | 다음 날 결제 화면에서 사용량이 더 늘지 않는지 확인 |

---

## **회고**

- **내 PC 테스트와 외부 주소 요청의 차이**: 내 PC에서는 MySQL, 암호, 주소가 다 내 컴퓨터 안에 있어서 신경 쓸 게 없었다. 배포하니 DB 주소(RDS 엔드포인트), DB 계정, 암호, 프론트 주소가 전부 달라져서 설정을 local/prod로 나누고 값은 환경 변수로 넣어야 했다. 같은 JAR가 프로필과 환경 변수만으로 다른 DB에 붙는 걸 직접 확인했다.
- **가장 오래 막힌 문제**: 서버가 `Unable to determine Dialect`로 안 켜졌는데, 로그를 `grep`으로 거슬러 올라가니 진짜 원인은 `Access denied for user 'admin'`이었다. 붙여넣은 DB 암호가 틀렸던 것이라, `MYSQL_PWD`로 먼저 DB 접속을 시험한 뒤 암호를 다시 넣어 해결했다. 마지막 에러가 아니라 처음 `Caused by`를 봐야 한다는 걸 배웠다.