- Swagger 문서 화면 전체 목록과, 즐겨찾기 등록 API를 펼친 화면을 캡처해 주세요.

![스크린샷 2026-11-26 045325.png](images/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202026-11-26%20045325.png)
![스크린샷 2026-11-26 045340.png](images/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202026-11-26%20045340.png)
![스크린샷 2026-11-26 045511.png](images/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202026-11-26%20045511.png)
![스크린샷 2026-11-26 045529.png](images/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202026-11-26%20045529.png)
![스크린샷 2026-11-26 045545.png](images/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202026-11-26%20045545.png)
![스크린샷 2026-11-26 045552.png](images/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202026-11-26%20045552.png)

- Authorize 버튼으로 토큰을 넣고 `POST /favorites`를 성공시킨 화면(201)과, 한 번 더 호출해 409가 나온 화면을 캡처해 주세요.

![스크린샷 2026-11-26 045651.png](images/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202026-11-26%20045651.png)
![스크린샷 2026-11-26 045700.png](images/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202026-11-26%20045700.png)

- 단위 테스트와 통합 테스트가 모두 통과한 실행 결과를 캡처해 주세요.
- 
![스크린샷 2026-11-26 034406.png](images/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202026-11-26%20034406.png)
![스크린샷 2026-11-26 034636.png](images/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202026-11-26%20034636.png)
- 
- 중복 검사를 지웠을 때 실패한 테스트의 오류 메시지를 캡처하고, 어떤 테스트가 왜 실패했는지 한 문장으로 적어 주세요.

![스크린샷 2026-11-26 034232.png](images/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202026-11-26%20034232.png)

code에 FAVORITE409_1 가 날아올 걸 예상했지만 COMMON4091이 날아와서 실패

![스크린샷 2026-11-26 045730.png](images/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202026-11-26%20045730.png)
![스크린샷 2026-11-26 045759.png](images/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202026-11-26%20045759.png)
![스크린샷 2026-11-26 045809.png](images/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202026-11-26%20045809.png)
![스크린샷 2026-11-26 043952.png](images/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7%202026-11-26%20043952.png)

    package com.umc.movie.controller;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.umc.movie.dto.req.CreateFavoriteRequest;
import com.umc.movie.dto.req.CreateRatingRequest;
import com.umc.movie.entity.Member;
import com.umc.movie.repository.MemberRepository;
import com.umc.movie.repository.RatingRepository;
import com.umc.movie.util.JwtUtil;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.transaction.annotation.Transactional;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@SpringBootTest
@AutoConfigureMockMvc
@Transactional
public class RatingApiTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @Autowired
    private MemberRepository memberRepository;

    @Autowired
    private RatingRepository ratingRepository;

    @Autowired
    private JwtUtil jwtUtil;

    private Member member;
    private String authorizationHeader;

    @BeforeEach
    void setUp(){
        member = memberRepository.save(Member.builder()
                .email("challenger@umc.com")
                .password("$2a$10$abcdefghijklmnopqrstuv")
                .nickname("영화조아")
                .build());

        authorizationHeader = "Bearer " + jwtUtil.createAccessToken(member.getMemberId(), member.getEmail());
    }

    @Test
    @DisplayName("토큰 없이 평점을 등록하면 401과 AUTH401_2를 응답한다")
    void createRatingWithoutToken() throws Exception {
        mockMvc.perform(post("/ratings")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(new CreateRatingRequest(550L, 5, "굿"))))
                .andExpect(status().isUnauthorized())
                .andExpect(jsonPath("$.isSuccess").value(false))
                .andExpect(jsonPath("$.code").value("AUTH401_2"));
    }

    @Test
    @DisplayName("토큰을 담아 평점을 등록하면 201과 저장된 영화 ID를 응답한다")
    void createRating() throws Exception {
        mockMvc.perform(post("/ratings")
                        .header(HttpHeaders.AUTHORIZATION, authorizationHeader)
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(new CreateRatingRequest(550L, 5, "굿"))))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.code").value("COMMON201"))
                .andExpect(jsonPath("$.result.movieId").value(550));
    }
}
