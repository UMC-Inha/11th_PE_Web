- 개발 환경/운영 환경

  ### **1. 정의**

    - *개발 환경(local)**은 내가 코드를 고치고 바로 실행해 보는 곳이다. 내 컴퓨터의 MySQL, 내 컴퓨터의 비밀번호, 내 컴퓨터의 프론트 주소(`localhost:3000`)를 쓴다.
    - *운영 환경(prod)**은 실제 사용자가 접속하는 곳이다. 서버는 EC2, DB는 RDS, 프론트는 Vercel처럼 **주소와 비밀 값이 전부 다르다.**
    - 핵심은 **코드는 하나, 설정만 환경마다 다르게** 하는 것이다. 환경마다 코드를 따로 고치면 배포할 때마다 실수가 생긴다.

  ### **2. 두 환경 비교**

  | **구분** | **개발 (local)** | **운영 (prod)** |
      | --- | --- | --- |
  | 서버가 도는 곳 | 내 PC (IntelliJ) | EC2 |
  | DB | 내 PC MySQL `localhost:3306` | RDS MySQL 8.4 |
  | 스키마 정책 | `ddl-auto: validate` | `ddl-auto: validate` |
  | 비밀 값 | IntelliJ 실행 환경 변수 | EC2에서 `export`, `read -s` |
  | 설정 파일 | `application-local.yaml` | `application-prod.yaml` |

  ### **3. 스프링 프로필이 설정을 고르는 방법**

    - 스프링은 `application.yaml`(공통)을 먼저 읽고, 켜진 프로필 이름의 `application-{프로필}.yaml`을 **그 위에 덮어쓴다.**
    - 어떤 프로필을 켤지는 환경 변수 `SPRING_PROFILES_ACTIVE`로 정한다. 아무것도 안 정하면 `spring.profiles.default` 값을 쓴다.

    ```yaml
    # application.yaml (공통): 어느 환경이든 똑같은 값만 둠
    spring:
      profiles:
        default: local# 프로필을 안 정하면 local로 실행
      jpa:
        open-in-view: false
    jwt:
      secret: ${JWT_SECRET}
      access-expiration: ${JWT_ACCESS_EXPIRATION}
    ```

    ```yaml
    # application-local.yaml (개발): 프로필을 안 정하거나 local일 때 읽음
    spring:
      datasource:
        url: jdbc:mysql://localhost:3306/umc_movie
        username: ${DB_USER:root}# 환경 변수가 없으면 root
        password: ${DB_PASSWORD}
      jpa:
        hibernate:
          ddl-auto: validate
    ```

    ```yaml
    # application-prod.yaml (운영): EC2에서 SPRING_PROFILES_ACTIVE=prod일 때만 읽음
    server:
      address: 0.0.0.0# 밖에서 들어오는 요청도 받음
      port: 8080
    spring:
      datasource:
        url: jdbc:mysql://${DB_HOST}:3306/umc_movie
        username: ${DB_USER}
        password: ${DB_PASSWORD}
      jpa:
        hibernate:
          ddl-auto: validate# 운영 테이블은 앱이 절대 바꾸지 않음
    ```

  | **항목** | **`application-local.yaml`** | **`application-prod.yaml`** |
      | --- | --- | --- |
  | DB 주소 | `localhost:3306` (내 PC MySQL) | `${DB_HOST}:3306` (RDS 엔드포인트) |
  | DB 사용자 | `${DB_USER:root}` 기본값 root | `${DB_USER}` 꼭 넣어야 함 (admin) |
  | 서버 주소 | 기본값 (내 PC에서만 씀) | `0.0.0.0:8080` (밖에서도 받음) |
  | 스키마 | `validate` | `validate` |
    - 두 파일은 **같은 키**(`spring.datasource.url` 등)를 갖고 값만 다르다. 켜진 프로필 쪽 값이 쓰인다.
    - local에 `server.address`가 없는 건 내 PC에서는 기본 설정으로 충분하기 때문이다.
    - 서버 시작 로그에 `The following 1 profile is active: "prod"`가 찍히면 운영 설정으로 켜진 것이다.

  ### **4. 운영 DB에서 `ddl-auto`를 `validate`로 두는 이유**

  | **값** | **하는 일** | **운영에서 쓰면** |
      | --- | --- | --- |
  | `create-drop` | 시작할 때 테이블 생성, 끝날 때 삭제 | 서버 재시작마다 **회원·평점이 다 사라짐** |
  | `update` | 엔티티에 맞춰 테이블을 알아서 고침 | 의도하지 않은 컬럼 변경이 실제 데이터에 바로 반영됨 |
  | `validate` | 테이블과 엔티티가 맞는지 **검사만** 함 | 안 맞으면 서버가 안 켜짐. 데이터는 안전 |
- 빌드 산출물(JAR, dist)

  ### **1. 정의**

    - **빌드**는 소스 코드를 **실행할 수 있는 결과물로 바꾸는 과정**이다. 컴파일, 테스트, 묶기까지 한 번에 한다.
    - **빌드 산출물**은 그 결과로 나온 파일이다. 서버에는 소스 코드가 아니라 이 결과물만 올린다.
    - 스프링 부트는 **실행 가능한 JAR**(Java ARchive) 하나가 나온다. 내 코드와 라이브러리, 내장 톰캣까지 다 들어 있어서 `java -jar` 한 줄로 서버가 켜진다.
    - NestJS는 TypeScript를 JavaScript로 바꾼 **`dist` 폴더**가 나오고, 서버에서 `node dist/main.js`로 켠다.

  ### **2. `gradlew build`가 하는 일**

  | **순서** | **작업** | **실패하면** |
      | --- | --- | --- |
  | 1 | `compileJava`: `.java`를 `.class`로 컴파일 | 문법 오류로 멈춤 |
  | 2 | `test`: 9주차 단위·통합 테스트 실행 | 테스트가 하나라도 실패하면 JAR를 안 만듦 |
  | 3 | `bootJar`: 실행 가능한 JAR로 묶기 | - |
  | 4 | `jar`: 라이브러리 없는 일반 JAR(`-plain`)도 같이 만듦 | - |
    - 테스트가 빌드 안에 들어 있어서, **테스트를 통과한 코드만 배포 파일이 된다.** 9주차 테스트가 배포 전 안전장치가 되는 셈이다.

  ### **3. `build/libs`에 생기는 두 파일**

  | **파일** | **안에 든 것** | **`java -jar`로 실행** |
      | --- | --- | --- |
  | `movie-0.0.1-SNAPSHOT.jar` | 내 코드 + 모든 라이브러리 + 내장 톰캣 | 됨 (이걸 EC2로 보냄) |
  | `movie-0.0.1-SNAPSHOT-plain.jar` | 내 코드(.class)만 | 안 됨 (라이브러리가 없음) |

  ### **4. 코드 예시: 빌드부터 실행까지**

    ```powershell
    # 내 PC (movie 폴더)
    .\gradlew.bat build
    scp -i C:\aws-keys\umc-movie-key.pem build\libs\movie-0.0.1-SNAPSHOT.jar ec2-user@16.178.128.161:~/
    ```

    ```bash
    # EC2: 창을 닫아도 계속 돌도록 nohup, 로그는 app.log에 저장
    nohup java -jar movie-0.0.1-SNAPSHOT.jar>app.log2>&1 &
    tail -n20 app.log
    ```

  ### **5. 소스 코드 배포 vs 빌드 산출물 배포**

  | **비교** | **소스 코드를 올려서 서버에서 빌드** | **빌드 산출물(JAR)만 올림** |
      | --- | --- | --- |
  | 서버에 필요한 것 | JDK + Gradle + 소스 전체 | JDK(JRE)만 |
  | 서버 작업 | 빌드 시간·메모리 많이 씀 | `java -jar` 한 줄 |
  | 테스트 | 서버에서 다시 돌려야 함 | 내 PC에서 이미 통과한 파일 |
  | 비밀 값 노출 | 소스가 서버에 다 남음 |  |
- EC2와 RDS

  ### **1. 정의**

    - **EC2**(Elastic Compute Cloud)는 AWS가 빌려주는 **가상 컴퓨터**다. 운영체제(Amazon Linux)가 깔린 빈 컴퓨터를 받아서 직접 JDK를 깔고 JAR를 실행한다.
    - **RDS**(Relational Database Service)는 AWS가 대신 관리해 주는 **데이터베이스 서버**다. MySQL 설치, 백업, 패치를 AWS가 해 주고 나는 접속 주소(엔드포인트)만 받아서 쓴다.
    - 요청은 **브라우저 → EC2(스프링 서버) → RDS(MySQL)** 순서로 흐른다. 브라우저가 RDS에 직접 가는 일은 없다.

  ### **2. 둘의 차이**

  | **비교** | **EC2** | **RDS** |
      | --- | --- | --- |
  | 하는 일 | 우리 스프링 서버를 실행 | 회원·평점·북마크 데이터를 저장 |
  | 내가 관리하는 것 | OS 접속(ssh), JDK 설치, 서버 실행·재시작 | 테이블 만들기, 계정·암호 |
  | AWS가 관리하는 것 | 하드웨어 | 하드웨어 + MySQL 설치·백업·패치 |
  | 접속 방법 | `ssh -i 키.pem ec2-user@퍼블릭IP` | `mysql -h 엔드포인트 -u admin -p` (EC2 안에서만) |
  | 밖에서 접근 | 8080 포트를 열어 둠 | 퍼블릭 액세스 **아니요** |

  ### **3. 왜 DB를 EC2 안에 직접 깔지 않고 RDS를 쓰나**

  | **비교** | **EC2에 MySQL 직접 설치** | **RDS** |
      | --- | --- | --- |
  | 설치·업데이트 | 직접 | AWS가 함 |
  | 백업 | 직접 스크립트 작성 | 자동 백업 |
  | 서버를 지우면 | DB도 같이 사라짐 | 서버와 DB가 따로라 데이터는 남음 |

  ### **4. 코드 예시: EC2에서 RDS에 테이블 만들기**

    ```bash
    # 엔드포인트를 변수에 담음 (복사할 때 붙은 줄바꿈·옵션을 피하기 위함)
    read DB_HOST
    DB_HOST=${DB_HOST%% *}
    
    # 스키마 SQL 실행 (암호는 프롬프트에서 입력)
    mysql -h "$DB_HOST" -u admin -p<rds-schema.sql
    mysql -h "$DB_HOST" -u admin -p -e "USE umc_movie; SHOW TABLES;"
    ```

  ### **5. 비용과 정리**

    - EC2와 RDS는 **켜져 있는 시간만큼** 요금(크레딧)이 나간다. 스토리지와 스냅샷은 꺼 놔도 남아 있으면 요금이 생길 수 있다.
    - 실습이 끝나면 EC2는 **종료(Terminate)**, RDS는 **삭제**(최종 스냅샷 안 만들기)까지 해야 완전히 정리된다. "중지"만 하면 스토리지 비용은 계속 남는다.
    - EC2 퍼블릭 IP는 중지했다가 다시 켜면 바뀐다. 고정하려면 탄력적 IP가 필요하다.
- VPC와 보안 그룹

  ### **1. 정의**

    - **VPC**(Virtual Private Cloud)는 AWS 안에 만든 **나만의 사설 네트워크**다. EC2와 RDS가 같은 VPC 안에 있으면 내부 주소(`172.31.x.x`)로 서로 통신한다.
    - **서브넷**은 VPC를 다시 나눈 구역이다. 인터넷과 연결된 퍼블릭 서브넷에는 EC2를, 밖에서 못 들어오게 할 곳에는 DB를 둔다.
    - **보안 그룹**은 EC2·RDS 앞에 붙는 **방화벽 규칙 목록**이다. "어느 포트로, 누가(어느 IP나 어느 보안 그룹이) 들어올 수 있는지"를 인바운드 규칙으로 적는다. 적지 않은 건 전부 막힌다.

  ### **2. 우리 보안 그룹 규칙**

  | **보안 그룹** | **붙은 곳** | **포트** | **소스** | **이유** |
      | --- | --- | --- | --- | --- |
  | launch-wizard-1 | EC2 | 22 (SSH) | **내 IP/32** | 서버 접속은 나만 |
  | launch-wizard-1 | EC2 | 8080 | 0.0.0.0/0 (인터넷 전체 = 위치 무관) | 누구나 API를 호출해야 함 |
  | rds-ec2-1 | RDS | 3306 | **EC2의 보안 그룹** (ec2-rds-1) | DB는 우리 서버만 접속 |
    - RDS 규칙의 소스가 IP가 아니라 **보안 그룹**인 게 핵심이다. EC2의 IP가 바뀌어도 "이 보안 그룹이 붙은 EC2"라는 조건은 그대로라서 규칙을 안 고쳐도 된다.

  ### **3. 소스 값 읽는 법**

  | **소스** | **뜻** |
      | --- | --- |
  | `0.0.0.0/0` | 인터넷 전체 |
  | `1.2.3.4/32` | 딱 그 IP 하나 |
  | `172.31.0.0/16` | VPC 안 내부 주소 전체 |
  | `sg-xxxx` | 그 보안 그룹이 붙은 리소스만 |

  ### **4. DB 포트를 인터넷에 열면 생기는 일**

  | **비교** | **3306을 0.0.0.0/0에 열기** | **3306을 EC2 보안 그룹에만 열기** |
      | --- | --- | --- |
  | 접속 가능한 곳 | 전 세계 누구나 (암호만 맞으면) | 우리 EC2만 |
  | 위험 | 자동 스캐너가 암호 대입 공격 | 암호가 새도 밖에서는 못 들어옴 |
  | 내 PC에서 DB 직접 접속 | 가능 |  |
- 환경변수와 비밀 값

  ### **1. 정의**

    - **환경변수**는 프로그램 바깥(운영체제·터미널)에 저장해 두고 프로그램이 실행될 때 읽어 가는 값이다. 코드를 안 고치고 값만 바꿀 수 있다.
    - **비밀 값**은 새면 안 되는 값이다. DB 암호, JWT 서명 키, `.pem` 키 파일이 여기에 해당한다.
    - 원칙은 **비밀 값은 코드와 GitHub에 절대 넣지 않고, 실행하는 곳에서 환경변수로 넣는다**는 것이다.

  ### **2. 우리 서버가 읽는 환경변수**

  | **이름** | **값 (운영)** | **비밀인가** |
      | --- | --- | --- |
  | `SPRING_PROFILES_ACTIVE` | `prod` | 아님 |
  | `DB_HOST` | RDS 엔드포인트 | 반쯤 (밖에선 못 들어와도 굳이 공개 안 함) |
  | `DB_USER` | `admin` | 아님 |
  | `DB_PASSWORD` | RDS 마스터 암호 | **비밀** |
  | `JWT_SECRET` | 랜덤 64글자 | **비밀** |
  | `JWT_ACCESS_EXPIRATION` | `3600` (초) | 아님 |
  | `FRONTEND_ORIGIN` | Vercel 주소 | 아님 |

  ### **3. 코드 예시: 비밀 값을 화면과 기록에 안 남기기**

    ```bash
    # -s: 입력한 글자를 화면에 안 보여 줌, 명령 기록(history)에도 값이 안 남음
    read -s DB_PASSWORD&&export DB_PASSWORD
    
    # 서명 키는 사람이 정하지 않고 랜덤으로 만듦
    export JWT_SECRET=$(openssl rand -base6448)
    
    # 서버를 켜기 전에 암호가 맞는지 먼저 확인
    MYSQL_PWD="$DB_PASSWORD" mysql -h "$DB_HOST" -u admin -e "SELECT 1"
    ```

    ```yaml
    # application-prod.yaml에는 값이 아니라 "이름"만 적음
    password: ${DB_PASSWORD}
    ```

  ### **4. 비밀 값을 코드에 적었을 때 vs 환경변수로 넣었을 때**

  | **비교** | **yaml에 직접 적기** | **환경변수** |
      | --- | --- | --- |
  | GitHub 노출 | 커밋하는 순간 공개 (지워도 기록에 남음) | 코드에는 이름만 있음 |
  | 환경마다 다른 값 | 파일을 고쳐서 다시 빌드 | 같은 JAR에 값만 바꿔 실행 |
  | 값이 샜을 때 | 코드 수정 + 재배포 + 기록 정리 | 값만 바꾸고 재시작 |
- CORS와 Origin

  ### **1. 정의**

    - **Origin**은 `스킴://호스트:포트` 세 가지를 묶은 **출처**다. 셋 중 하나라도 다르면 다른 Origin이다. 뒤의 경로(`/movies`)는 Origin에 안 들어간다.
    - 브라우저는 기본적으로 **같은 Origin의 응답만 읽게** 한다(동일 출처 정책).
    - **CORS**(Cross-Origin Resource Sharing)는 서버가 "이 Origin은 내 응답을 읽어도 된다"고 **응답 헤더로 허락해 주는 방법**이다. 서버가 `Access-Control-Allow-Origin`에 그 Origin을 담아 보내야 브라우저가 응답을 넘겨준다.

  ### **2. 같은 Origin인지 판단하기 (기준: `http://16.178.128.161:8080`)**

  | **요청한 페이지** | **같은 Origin?** | **이유** |
      | --- | --- | --- |
  | `http://16.178.128.161:8080/swagger-ui/index.html` | 같음 | 세 개 다 같음 |
  | `http://localhost:3000` | 다름 | 호스트·포트가 다름 |
  | `https://내프로젝트.vercel.app` | 다름 | 스킴·호스트·포트 다 다름 |
    - 그래서 배포 서버의 Swagger에서 누른 요청은 CORS와 상관없이 됐고, Vercel 프론트에서 부를 때는 CORS 허락이 필요하다.

  ### **3. 코드 예시: 허용 Origin을 환경변수로 받기**

    ```java
    // 배포한 프론트 주소. 값이 없으면 로컬 Next.js 주소를 씀
    @Value("${FRONTEND_ORIGIN:http://localhost:3000}")
    private String frontendOrigin;
    
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**")
                .allowedOrigins("http://localhost:5173","http://localhost:3000", frontendOrigin)
                .allowedMethods("GET","POST","PATCH","DELETE","OPTIONS")
                .allowedHeaders("*");
    }
    ```

    - 응답 헤더에 `vary: Origin, Access-Control-Request-Method, Access-Control-Request-Headers`가 찍힌 건 스프링 CORS 설정이 켜져 있다는 표시다.
    - `Authorization` 헤더를 붙인 요청은 브라우저가 먼저 `OPTIONS`로 "보내도 돼요?"를 물어본다(프리플라이트). 그래서 `allowedMethods`에 `OPTIONS`가 들어 있다.

  ### **4. CORS가 막는 것과 안 막는 것**

  | **비교** | **브라우저 (Vercel 프론트)** | **Postman, curl, Swagger(같은 Origin)** |
      | --- | --- | --- |
  | CORS 검사 | 함 | 안 함 |
  | 허용 목록에 없으면 | 서버는 응답했는데 **브라우저가 숨김** (콘솔에 CORS 오류) | 그대로 응답 받음 |
  | 뜻 | 서버 보안이 아니라 **사용자 브라우저 보호 장치** | - |
    - "Postman은 되는데 브라우저만 안 된다"면 CORS부터 의심한다.

  ### **5. CORS와 다른 문제: 혼합 콘텐츠**

  | **문제** | **원인** | **해결** |
      | --- | --- | --- |
  | CORS 오류 | 서버 허용 목록에 프론트 Origin이 없음 | `allowedOrigins`에 추가 |
  | 혼합 콘텐츠(Mixed Content) | **https** 페이지가 **http** API를 부름 | 서버도 HTTPS로 제공하거나, 프론트 서버(Next.js rewrites)를 거쳐 호출 |
    - Vercel은 https, 우리 EC2는 http라서 CORS를 열어도 브라우저가 혼합 콘텐츠로 막을 수 있다.