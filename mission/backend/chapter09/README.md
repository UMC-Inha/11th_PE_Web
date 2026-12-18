# chapter09

## **1. 구현 내용**

Swagger를 활용하여 기존에 설명이 작성되지 않은 평점, 회원 정보, 즐겨찾기 API를 문서화하였다.

`@Operation`을 사용하여 각 API의 기능을 설명하고, `@SecurityRequirement`를 적용하여 JWT 토큰이 필요한 API를 구분하였다. 또한 `@ApiResponses`를 사용하여 성공 및 실패 응답의 HTTP 상태 코드와 오류 코드를 명시하였다.

`RatingServiceTest`를 생성하고 Mockito를 활용하여 같은 영화에 평점을 중복 등록하는 경우와 다른 회원의 평점을 수정하는 경우에 대한 단위 테스트를 작성하였다. `assertThrows()`와 `assertThat()`을 사용하여 예외의 상태 코드와 오류 코드를 검증하였다.

추가로 `RatingApiTest`를 생성하고 MockMvc를 활용하여 JWT 토큰 없이 평점을 등록하는 경우와 토큰을 포함하여 평점을 등록하는 경우에 대한 통합 테스트를 작성하였다.

## **2. Swagger API 문서화 결과**

### **2-1. 전체 API 문서화**

평점 등록·수정·삭제, 회원별 평점 조회, 내 정보 조회·수정, 즐겨찾기 목록 조회·여부 확인·해제 API를 문서화하였다.

![전체 API 문서화](./images/mission-01.png)

### **2-2. 평점 등록 API**

**POST /ratings - 성공 및 실패 응답 문서화**

![평점 등록 API](./images/mission-02.png)

### **2-3. 평점 수정 API**

**PATCH /ratings/{ratingId} - 성공 및 실패 응답 문서화**

![평점 수정 API](./images/mission-03.png)

## **3. 평점 API 테스트**

### **3-1. 단위 테스트**

`RatingServiceTest.java`

| 테스트 내용 | 테스트 결과 | 통과 여부 |
| --- | --- | --- |
| 같은 영화에 평점 중복 등록 | 409 Conflict, RATING409_1 | 성공 |
| 다른 회원의 평점 수정 | 403 Forbidden, RATING403_1 | 성공 |

![단위 테스트](./images/mission-04.png)

### **3-2. 통합 테스트**

`RatingApiTest.java`

| 테스트 내용 | 테스트 결과 | 통과 여부 |
| --- | --- | --- |
| 토큰 없이 평점 등록 | 401 Unauthorized, AUTH401_2 | 성공 |
| 토큰을 포함하여 평점 등록 | 201 Created, COMMON201 | 성공 |

![통합 테스트](./images/mission-05.png)

## **4. 전체 테스트 결과**

기존 실습에서 작성한 테스트와 미션에서 작성한 테스트를 함께 실행하였다.

전체 테스트 12개가 모두 통과하였으며, 실패 및 건너뛴 테스트 없이 성공률 100%를 확인하였다.

![전체 테스트](./images/mission-06.png)