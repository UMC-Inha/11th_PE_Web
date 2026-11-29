- Swagger / OpenAPI
  - **OpenAPI**
    - REST API의 구조와 사용 방법을 정의하는 표준 명세
    - API 경로, HTTP 메서드, 요청 파라미터, 응답 데이터, 상태 코드, 인증 방식 등을 JSON 또는 YAML 형식으로 정의함

        ```java
        openapi: 3.0.3
        info:
          title: 영화 API
          version: 1.0.0
        
        paths:
          /movies/{movieId}:
            get:
              summary: 영화 상세 조회
              parameters:
                - name: movieId
                  in: path
                  required: true
                  schema:
                    type: integer
        
              responses:
                '200':
                  description: 영화 조회 성공
                  content:
                    application/json:
                      schema:
                        type: object
                        properties:
                          movieId:
                            type: integer
                          title:
                            type: string
                          rating:
                            type: number
                '404':
                  description: 영화를 찾을 수 없음
        ```

  - **Swagger**
    - OpenAPI 명세를 기반으로 API를 문서화하고 테스트할 수 있도록 지원하는 도구 모음
    - Swagger UI를 사용하면 브라우저에서 API 명세를 확인하고 직접 요청을 보낼 수 있음
  - **사용하는 이유**
    - 프런트엔드와 백엔드 개발자가 동일한 API 명세를 기반으로 개발할 수 있음
    - 별도의 클라이언트 구현 없이 API에 요청을 보내고 응답을 확인할 수 있음
    - API 변경 사항을 공유하고 관리하기 쉬움
  - **Spring에서 사용하는 방법**
    - springdoc-openapi 라이브러리를 사용하면 Controller와 DTO 등의 정보를 기반으로 OpenAPI 문서를 자동 생성할 수 있음
    - @Operation : API의 목적 및 설명 정의
    - @Parameter : 요청 파라미터 설명
    - @ApiResponse : 응답 상태 코드 및 응답 설명
    - @Schema : DTO의 필드 설명 및 예시 정의
    - SecurityScheme : JWT 등의 인증 방식 정의
- 단위 테스트
  - **하나의 메서드나 클래스 등 작은 코드 단위가 의도한 대로 동작하는지 독립적으로 검증하는 테스트**
  - 테스트 대상이 의존하는 외부 객체를 Mock 객체로 대체하여 테스트 대상의 로직에 집중할 수 있음
    - Service를 테스트한다면 Repository를 Mock 객체로 대체
    - 실제 DB에 접근하지 않고 비즈니스 로직을 검증
    - 외부 의존성이 없는 로직이라면 Mock을 사용하지 않아도 됨
  - **예시**
    - 이미 즐겨찾기에 등록한 영화라면 예외가 발생하는지 확인
    - 존재하지 않는 회원이라면 예외가 발생하는지 확인
    - 정상적인 요청이라면 Repository의 save()를 호출하는지 확인
  - **특징**
    - 일반적으로 Spring Context를 로드하거나 DB에 연결하지 않아 실행 속도가 빠름
    - 테스트 범위가 작아 실패했을 때 원인을 파악하기 쉬움
    - 실제 DB의 제약 조건이나 다른 계층과의 연동 문제까지 검증할 수는 없음
  - **Spring에서 사용하는 방법**
    - @ExtendWith(MockitoExtension.class) : JUnit 테스트에서 Mockito를 사용할 수 있도록 확장 기능 등록
    - @Mock : 의존 객체를 Mock 객체로 생성
    - @InjectMocks : 테스트 대상 객체에 Mock 객체를 주입
    - @Test : 테스트 메서드 지정
    - @DisplayName : 테스트의 목적을 설명하는 이름 지정
  - 내부 구현 방식보다는 **주어진 입력과 상황에서 의도한 결과가 나오는지**를 중심으로 테스트하는 것이 좋음
- 통합 테스트
  - **여러 구성 요소를 연결했을 때 서로 정상적으로 동작하는지 검증하는 테스트**
    - 단위 테스트에서 개별적으로 검증한 객체들이 실제로 연동될 때 발생하는 문제를 확인
    - 필요에 따라 실제 Repository, DB, Spring Bean 등을 사용
  - **예시**
    - Service에서 Repository를 호출했을 때 실제 DB에 데이터가 저장되는지 확인
    - 저장한 데이터를 정상적으로 조회할 수 있는지 확인
    - 동일한 회원과 영화의 조합을 저장할 때 UNIQUE 제약 조건이 동작하는지 확인
    - 예외가 발생했을 때 트랜잭션이 정상적으로 롤백되는지 확인
  - **특징**
    - 실제 실행 환경에 가까운 상태에서 테스트할 수 있음
    - 단위 테스트에서 발견하지 못하는 설정, 쿼리, 트랜잭션 등의 문제를 발견할 수 있음
    - 단위 테스트보다 일반적으로 실행 속도가 느리고 오류 원인을 파악하기 어려움
  - **Spring에서 사용하는 방법**
    - @SpringBootTest : 전체 Spring Application Context를 로드하여 테스트
    - @DataJpaTest : JPA 및 Repository 관련 구성 요소를 중심으로 테스트
    - @Autowired : Spring이 관리하는 실제 Bean을 주입
    - @Transactional : 테스트 트랜잭션에 포함된 DB 변경 사항을 테스트 종료 후 기본적으로 롤백
  - **테스트용 DB**
    - H2 : 메모리 기반 DB로 구성과 실행이 간편하지만 MySQL과 문법이나 동작 방식에 차이가 있을 수 있음
    - 별도의 MySQL DB : 운영 환경과 동일한 DB 종류를 사용하여 검증 가능
    - Testcontainers : Docker를 이용하여 테스트에 필요한 DB를 실행하고 관리하는 방식
    - 테스트 과정에서 데이터가 변경될 수 있으므로 운영 DB와 분리된 환경에서 실행해야 함
  - 통합 테스트라고 해서 반드시 전체 계층을사용해야 하는 것은 아니며, **검증하려는 구성 요소 간의 연동 범위에 따라 결정해도 됨**
- Mock, Stub
  - **테스트 대상이 의존하는 실제 객체를 대신하기 위한 테스트 대역(Test Double)의 종류**
    - 외부 API, Repository, DB 등에 직접 의존하지 않고 테스트할 수 있도록 함
    - 외부 환경에 관계없이 원하는 테스트 상황을 구성할 수 있음
  - **Stub**
    - 특정 메서드가 호출되었을 때 미리 설정한 값을 반환하거나 예외를 발생시키는 역할
    - 테스트 대상에 필요한 상황을 만들어 주는 것이 목적
    - 예시 : 회원을 조회하면 특정 회원 객체를 반환하도록 설정

      ```java
      given(memberRepository.findById(1L))
          .willReturn(Optional.of(member));
      ```

    - 실제 DB에서 회원을 조회하지 않고도 회원이 존재하는 상황을 만들 수 있음
  - **Mock**
    - 실제 객체를 대신하면서 메서드 호출 여부, 호출 횟수, 전달된 인자 등을 검증할 수 있는 객체
    - 테스트 대상이 의존 객체와 올바르게 상호작용했는지 확인하는 것이 목적

      ```java
      verify(favoriteRepository)
          .save(any(Favorite.class));
      ```

    - save()가 정확히 한 번 호출되었는지 검증
    - any(Favorite.class)는 어떤 Favorite 객체가 전달되어도 허용한다는 의미이므로 객체 내부의 값까지 검증하지는 않음
  - **Mockito에서의 Mock과 Stub**
    - @Mock으로 생성한 객체에 given().willReturn()을 사용하여 Stub의 역할을 수행하게 할 수도 있음
    - Mock과 Stub은 반드시 서로 다른 객체를 의미하는 것이 아니라 테스트 대역의 역할에 따른 구분임
  - **Mock 주요 메서드**
    - given() : 특정 메서드의 동작을 미리 설정
    - willReturn() : 메서드의 반환값 설정
    - willThrow() : 메서드 호출 시 발생할 예외 설정
    - verify() : 메서드 호출 여부 검증
    - times(n) : 호출 횟수 검증
    - never() : 호출되지 않았는지 검증
- given-when-then
  - **테스트 코드를 상황 설정, 행동 실행, 결과 검증의 세 단계로 구분하여 작성하는 방식**
  - 테스트 코드의 가독성을 높이고 어떤 상황에서 어떤 결과를 기대하는지 명확하게 표현할 수 있음
  - BDD(Behavior Driven Development)에서 사용하는 대표적인 테스트 구성 방식
  - **Given 상황 설정**
    - 테스트에 필요한 객체 및 데이터 생성
    - Mock 객체의 반환값과 동작 설정
    - 테스트를 실행하기 위한 사전 조건 구성
  - **When 행동 실행**
    - 실제로 검증하고자 하는 메서드를 실행
    - 일반적으로 하나의 테스트에서 하나의 핵심 행동을 검증하도록 구성
  - **Then 결과 검증**
    - 반환값이 예상한 값과 일치하는지 확인
    - 예상한 예외가 발생했는지 확인
    - 의존 객체의 메서드가 정상적으로 호출되었는지 확인
  - **예시**

    ```java
    @Test
    @DisplayName("영화를 즐겨찾기에 추가할 수 있다")
    void addFavoriteTest() {
        // given
        given(memberRepository.findById(1L))
            .willReturn(Optional.of(member));
    	  given(favoriteRepository.existsByMemberIdAndMovieId(1L, 550L))            
    	  .willReturn(false);
    
    // when        
    favoriteService.addFavorite(1L, 550L);
    
    // then
    
    verify(favoriteRepository).save(any(Favorite.class));
    
    }
    ```

  - **결과를 검증하는 방법**
    - assertThat() : 실제 반환값이나 객체의 상태 검증
    - assertThatThrownBy() : 예상한 예외가 발생하는지 검증
    - verify() : Mock 객체와의 상호작용 검증
  - given-when-then은 특정 라이브러리의 문법이 아닌 테스트 코드의 작성 패턴
    - 단위 테스트와 통합 테스트 모두에서 사용
- 회귀 테스트
  - **기존 코드를 수정하거나 새로운 기능을 추가했을 때 이전에 정상적으로 동작하던 기능이 여전히 정상적으로 동작하는지 검증하는 테스트**
  - 코드 변경으로 인해 기존 기능에 문제가 발생하는 것을 회귀(Regression)라고 함
  - **예시**
    - 기존에는 즐겨찾기 추가, 조회, 삭제 기능이 모두 정상적으로 동작함
    - 이후 JWT 인증을 적용하면서 회원 정보를 가져오는 방식을 변경함
    - 변경 이후 즐겨찾기 추가는 정상적으로 동작하지만 삭제 기능에서 오류가 발생할 수 있음
    - 기존에 작성한 테스트 코드를 다시 실행하여 이러한 문제를 발견할 수 있음
  - **버그 수정 시 활용하는 방법**
    1. 발견한 버그를 재현하는 테스트 코드 작성
    2. 테스트가 실패하는지 확인
    3. 실제 서비스 코드의 버그 수정
    4. 테스트가 통과하는지 확인
    5. 해당 테스트를 남겨 두어 이후 동일한 문제가 다시 발생하는지 검증
  - **CI/CD에서 활용하는 방법**
    - GitHub Actions 등을 사용하여 Push 또는 PR 생성 시 자동으로 테스트 실행
    - 테스트가 실패하면 Merge 또는 배포를 제한하도록 설정할 수 있음
    - 코드 변경이 발생할 때마다 기존 기능의 정상 동작 여부를 자동으로 확인
  - 회귀 테스트는 단위 테스트, 통합 테스트처럼 테스트 범위를 기준으로 구분하는 개념이 아니라 **테스트를 수행하는 목적에 따른 구분**
    - 기존에 작성한 단위 테스트와 통합 테스트를 코드 변경 이후 다시 실행하는 것 역시 회귀 테스트에 해당함
  - 테스트 코드의 가치는 현재 구현한 기능을 검증하는 것뿐만 아니라 **미래에 코드를 수정하거나 리팩토링할 때 기존 기능의 안정성을 확인할 수 있다는 점**에도 있음