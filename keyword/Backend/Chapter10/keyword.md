- 개발 환경/운영 환경
    
    ### 개발 환경
    
    개발 환경은 **기능을 구현하고 수정·테스트하는 환경**이다. 주로 개발자의 컴퓨터에서 실행하며, 테스트 데이터와 개발용 설정을 사용한다.
    
    - `localhost`로 접근
    - 코드 변경을 빠르게 확인
    - 상세 로그와 디버깅 기능 사용
    - 개발용 DB와 외부 API 테스트 계정 사용
    
    ### 운영 환경
    
    운영 환경은 **실제 사용자가 서비스를 이용하는 환경**이다. 실제 데이터를 처리하므로 안정성, 보안과 장애 대응이 중요하다.
    
    - 배포된 도메인으로 접근
    - 운영 DB와 실제 서비스 계정 사용
    - HTTPS와 접근 권한 설정
    - 로그·모니터링·백업·복구 체계 필요
    - 내부 오류나 비밀 값이 사용자에게 노출되지 않도록 관리
    
    | 구분 | 개발 환경 | 운영 환경 |
    | --- | --- | --- |
    | 목적 | 구현과 테스트 | 실제 서비스 제공 |
    | 데이터 | 테스트 데이터 | 실제 사용자 데이터 |
    | 설정 | 디버깅 편의 중심 | 보안과 안정성 중심 |
    | 장애 영향 | 주로 개발자에게 영향 | 사용자와 서비스에 영향 |
    
    Spring Boot에서는 Profile로 환경별 설정을 구분할 수 있다.
    
    ```
    application.yml       → 공통 설정
    application-dev.yml   → 개발 환경 설정
    application-prod.yml  → 운영 환경 설정
    ```
    
    ```
    java -jar app.jar --spring.profiles.active=prod
    ```
    
    단, 파일을 나누는 것만으로 비밀 값이 보호되지는 않는다. 비밀번호와 키는 별도로 주입해야 한다.
    
    > 같은 애플리케이션 코드라도 환경에 따라 DB 주소, 인증 정보와 운영 설정을 다르게 적용한다.
    > 
- 빌드 산출물(JAR, dist)
    
    빌드 산출물은 **소스 코드를 실행하거나 배포할 수 있도록 가공한 결과물**이다.
    
    ### Spring Boot의 실행 가능한 JAR
    
    Spring Boot의 실행 가능한 JAR에는 컴파일된 클래스, 리소스와 실행에 필요한 라이브러리 등이 포함된다. 일반적인 웹 애플리케이션에서는 내장 서버도 함께 포함한다.
    
    ```
    ./gradlew bootJar
    ```
    
    기본적으로 다음 위치에 생성된다.
    
    ```
    build/libs/프로젝트명-버전.jar
    ```
    
    배포 서버에서는 Java 실행 환경을 준비한 뒤 실행한다.
    
    ```
    java -jar app.jar
    ```
    
    모든 JAR가 독립적으로 실행 가능한 것은 아니다. Spring Boot의 `bootJar`는 일반 라이브러리 JAR와 구분되는 실행 가능한 산출물을 만든다. docs.spring.io
    
    ### Vite 기반 React의 `dist`
    
    Vite 프로젝트에서는 일반적으로 다음 명령으로 운영용 파일을 생성한다.
    
    ```
    npm run build
    ```
    
    기본 출력 디렉터리는 `dist`이며, HTML·CSS·JavaScript 등의 정적 파일이 들어간다.
    
    ```
    dist/
    ├── index.html
    └── assets/
    ```
    
    이 파일들은 Nginx나 정적 호스팅 서비스가 브라우저에 전달하고, JavaScript는 브라우저에서 실행된다. Vite
    
    | 구분 | 실행 가능한 JAR | `dist` |
    | --- | --- | --- |
    | 대표 용도 | Spring Boot 백엔드 | Vite 기반 프론트엔드 |
    | 내용 | 클래스·리소스·라이브러리 | HTML·CSS·JavaScript |
    | 사용 방식 | JVM에서 서버 프로그램 실행 | 웹 서버가 파일을 제공하고 브라우저가 실행 |
    
    > JAR는 주로 서버에서 실행하는 패키지이고, `dist`는 브라우저에 제공할 정적 파일을 담는 디렉터리다. Next.js의 기본 빌드 결과는 `dist`가 아니라 `.next`다.
    > 
- EC2와 RDS
    
    ### EC2
    
    EC2는 **AWS에서 가상 서버를 빌려 사용하는 서비스**다.
    
    운영체제와 실행 환경을 구성하고 Spring Boot, Nginx나 Docker 등을 실행할 수 있다.
    
    ```
    EC2
    → Java 실행 환경 설치
    → Spring Boot JAR 실행
    → API 요청 처리
    ```
    
    서버의 운영체제 업데이트, 애플리케이션 실행·재시작과 보안 설정 등은 사용자가 관리해야 한다.
    
    ### RDS
    
    RDS는 **관계형 데이터베이스의 운영을 AWS가 일부 관리해 주는 서비스**다. MySQL, PostgreSQL 같은 DB 엔진을 사용할 수 있으며 백업·유지보수 등의 관리 기능을 제공한다.
    
    일반적인 구성에서는 EC2가 애플리케이션을 실행하고 RDS가 데이터를 저장한다. Amazon Relational Database Service
    
    ```
    사용자 요청
    → EC2의 Spring Boot
    → RDS에서 데이터 조회·수정
    ```
    
    | 구분 | EC2 | RDS |
    | --- | --- | --- |
    | 핵심 역할 | 프로그램 실행 | 관계형 데이터 저장 |
    | 대표 실행 대상 | Spring Boot, Nginx, Docker | MySQL, PostgreSQL |
    | 관리 책임 | 운영체제부터 직접 관리 | DB 운영 일부를 AWS가 관리 |
    
    RDS를 사용해도 테이블 설계, SQL 최적화, DB 계정 권한과 백업 정책 선택까지 자동으로 해결되는 것은 아니다.
    
    > EC2는 애플리케이션 실행 공간이고, RDS는 관리형 관계형 데이터베이스다.
    > 
- VPC와 보안 그룹
    
    ### VPC
    
    VPC는 **AWS 안에서 구성하는 논리적으로 분리된 가상 네트워크**다.
    
    VPC 안에서 다음을 정한다.
    
    - 사용할 IP 주소 범위
    - 서브넷 구분
    - 트래픽이 이동할 경로인 라우팅 테이블
    - 인터넷이나 다른 네트워크와의 연결
    
    예를 들어 외부 요청을 받는 영역과 DB처럼 외부에 직접 공개하지 않는 영역을 나눌 수 있다. AWS에서도 애플리케이션과 비공개 DB를 같은 VPC에 구성하는 방식을 설명한다. Amazon Relational Database Service
    
    ### 보안 그룹
    
    보안 그룹은 **EC2나 RDS 등에 연결하여 허용할 통신을 정하는 가상 방화벽**이다.
    
    | 규칙 | 의미 |
    | --- | --- |
    | 인바운드 | 해당 자원으로 들어오는 통신 |
    | 아웃바운드 | 해당 자원에서 나가는 통신 |
    
    예를 들어 다음처럼 설정할 수 있다.
    
    | 대상 | 인바운드 허용 예시 |
    | --- | --- |
    | 외부 요청을 받는 웹 서버 | HTTPS 443번 포트 |
    | Spring Boot EC2 | ALB 보안 그룹에서 오는 8080번 |
    | MySQL RDS | 애플리케이션 EC2 보안 그룹에서 오는 3306번 |
    
    RDS의 DB 포트를 인터넷 전체에 공개하기보다, 애플리케이션의 보안 그룹만 허용하는 방식으로 접근을 제한할 수 있다. Amazon Relational Database Service
    
    보안 그룹은 **상태 저장 방식(stateful)**이다. 허용된 연결의 응답 트래픽은 반대 방향 규칙을 별도로 추가하지 않아도 허용된다. Amazon Virtual Private Cloud
    
    > VPC는 네트워크 구조와 경로를 구성하고, 보안 그룹은 자원에 허용할 통신을 제한한다. 보안 그룹만 열어도 라우팅 경로가 없으면 연결되지 않는다.
    > 
- 환경변수와 비밀 값
    
    ### 환경변수
    
    환경변수는 **프로그램이 실행되는 환경에서 전달받는 설정값**이다.
    
    코드를 수정하지 않고 환경마다 다른 설정을 적용할 수 있다.
    
    ```
    DB_URL
    DB_USERNAME
    DB_PASSWORD
    JWT_SECRET
    ```
    
    Spring Boot에서는 다음처럼 참조한다.
    
    ```yaml
    spring:
      datasource:
        url: ${DB_URL}
        username: ${DB_USERNAME}
        password: ${DB_PASSWORD}
    
    jwt:
      secret: ${JWT_SECRET}
    ```
    
    Spring Boot는 환경변수뿐 아니라 YAML, 외부 설정 파일과 명령행 인자 등으로 설정을 주입할 수 있다. docs.spring.io
    
    ### 비밀 값
    
    비밀 값은 **유출되면 계정·데이터·서비스에 피해를 줄 수 있는 정보**다.
    
    - DB 비밀번호
    - JWT 서명용 비밀키·개인키
    - 외부 API의 Secret Key
    - 클라우드 접근 키
    
    환경변수는 값을 전달하는 방법이지, 자체적으로 암호화하는 보안 기능은 아니다. 접근 권한을 제한하고 로그에도 출력하지 않아야 한다.
    
    운영에서는 Secrets Manager나 Parameter Store 같은 비밀 관리 도구를 활용할 수 있다. `.env` 등 비밀 값을 담은 파일은 Git에 올리지 않는다. 이미 유출됐다면 파일을 지우는 것만으로 부족하며 해당 키를 폐기·교체해야 한다.
    
    ### 프론트엔드 환경변수 주의
    
    ```
    VITE_API_BASE_URL=https://api.example.com
    ```
    
    Vite의 `VITE_` 변수는 클라이언트 코드에 포함되므로 사용자가 확인할 수 있다. API 공개 주소에는 사용할 수 있지만 DB 비밀번호나 서버용 비밀키에는 사용할 수 없다. Vite
    
    > 모든 환경변수가 비밀 값인 것은 아니며, 비밀 값을 환경변수에 넣었다고 자동으로 안전해지는 것도 아니다.
    > 
- CORS와 Origin
    
    ### Origin
    
    Origin은 **프로토콜, 호스트와 포트의 조합**이다. 경로는 포함하지 않는다.
    
    ```
    https://example.com:443/books
    ```
    
    | 구성 | 값 |
    | --- | --- |
    | 프로토콜 | `https` |
    | 호스트 | `example.com` |
    | 포트 | `443` |
    | 경로 | `/books` — Origin에 포함되지 않음 |
    
    HTTPS는 기본 포트가 443이므로 다음 두 주소는 같은 Origin이다.
    
    ```
    https://example.com
    https://example.com:443/books
    ```
    
    반면 다음은 포트가 달라 서로 다른 Origin이다.
    
    ```
    http://localhost:5173
    http://localhost:8080
    ```
    
    ### CORS
    
    CORS는 **다른 Origin의 응답을 브라우저 JavaScript가 읽을 수 있도록 서버가 허용하는 방식**이다.
    
    브라우저의 동일 출처 정책(SOP)은 다른 Origin의 응답 접근을 제한한다. 서버는 CORS 응답 헤더로 허용할 Origin 등을 알려준다. MDN
    
    예를 들어 프론트엔드와 백엔드가 다음처럼 나뉘어 있다면 CORS 설정을 확인해야 한다.
    
    ```
    프론트엔드: https://app.example.com
    백엔드:     https://api.example.com
    ```
    
    백엔드 응답 예시는 다음과 같다.
    
    ```
    Access-Control-Allow-Origin: https://app.example.com
    ```
    
    요청 방식이나 헤더에 따라 브라우저는 실제 요청 전에 `OPTIONS` 요청인 **Preflight**로 허용 여부를 확인한다.
    
    ### 주의할 점
    
    - CORS는 인증·인가를 대신하지 않는다.
    - CORS는 주로 브라우저가 적용하는 정책이다. Postman에서 성공해도 브라우저에서는 실패할 수 있다.
    - 쿠키를 포함하는 cross-origin 요청은 credentials 관련 설정도 필요하다.
    - credentials를 허용할 때 `Access-Control-Allow-Origin: *`를 사용할 수 없다.
    - 보안 그룹으로 연결 자체가 막혔다면 CORS 설정으로 해결할 수 없다.
    
    > 보안 그룹은 네트워크 통신을 제한하고, CORS는 브라우저가 다른 Origin의 응답을 읽도록 허용한다. 두 기능은 서로 다른 계층에서 동작한다.
    >