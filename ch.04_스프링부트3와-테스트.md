## 테스트코드

- 책에서 사용하는 테스트 패턴
- given-when-then 패턴은 테스트 코드를 세 단계로 구분해 작성하는 방식
- given 테스트 실행을 준비하는 단계 
- when 테스트를 진행하는 단계
- then 테스트를 검증하는 단계 

```java
@DisplayName("새로운 메뉴트를 저장한다.")
@Test
public void saveMenuTest(){
 //given : 메뉴를 저장하기 위한 준비 과정
final String name = "아메리카노";
final int price = 2000;
final Menu americano = new Menu(name, price);

// 2. when : 실제로 메뉴를 저장
fianl long savedId = menuService.save(americano);

// 3. then : 메뉴가 잘 추가되었는지 검증
final Menu savedMenu = menuService.findById(savedId).get();
assertThat(savedMenu.getName()).isEqualTo(Name);
assertThan(savedMenu.getPrice()).isEqualTo(price);
}
```

## JUnit이란?
- JUnit은 자바 언어를 위한 단위 테스트 프레임워크입니다.
- 단위 테스트란 작성한 코드가 의도대로 작동되는 작은 단위로 검증하는 것을 의미합니다.
- 단위는 보통 메서드 단위가 된다. 

## JUnit 특징
- 테스트 방식을 구분할 수 있는 애너테이션을제공
- @Test 애너테이션으로 메서드를 호출할 때마다 새 인스턴스를 생성, 독립 테스트 가능
- 예상 결과를 검증하는 어설션 메서드 제공
- 사용 방버이 단순, 테스트 코드 작성 시간이 적음
- 자동 실행, 자체 결과를 확인하고 즉각적인 피드백을 제공한다.

## 스프링 부트 스타터 테스트 목록
- JUnit : 자바 프로그래밍 언어용 단위 테스트 프레임워크
- Spring Test & Spring Boot Test : 스프링 부트 애플리케이션을 위한 통합 테스트 지원
- AssertJ : 검증문인 어설션을 작성하는 데 사용되는 라이브러리
- Hamcrest : 표현식을 이해하기 쉽게 만드는 데 사용되는 Matcher 라이브러리
- Mockito : 테스트에 사용할 가짜 객체인 목 객체를 쉽게 만들고, 관리하고, 검증 할 수 있게 지원하는 테스트 프레임워크
- JSONassert : JSON용 어설션 라이브러리
- JsonPath : JSON 데이터에서 특정 데이터를 선택하고 검색하기 위한 라이브러리

## 값이 같은지 확인하는 JUnit 코드 예시
```java
import org.junit.jupiter.api.Assertions;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

public class JUnitTest {
    @DisplayName("1+2는 3이다") //테스트 이름
    @Test //테스트 메소드
    public void junitTest() {
        int a = 1;
        int b = 2;
        int sum  = 3;

        Assertions.assertEquals(sum,a+b);

    }
}
```

## 값이 틀려서 실패하는 경우의 케이스
``` java
    @DisplayName("1+3는 4이다.")
    @Test
    public void junitFailedTest() {
        int a = 1;
        int b = 3;
        int sum  = 3;
        Assertions.assertEquals(sum,a+b);
    }
```

## JUnit Cycle 예제
``` java
import org.junit.jupiter.api.*;

public class JUnitCycleTest {
    @BeforeAll //전체 테스트를 시작하기 전에 1회 실행하므로 메서드는 static으로 선언
    static void beforeAll(){
        System.out.println("@Before All");
    }

    @BeforeEach //테스트 케이스를 시작하기 전마다 실행
    public void beforeEach(){
        System.out.println("@BeforeEach");
    }

    @Test
    public void test1(){
        System.out.println("test 1");
    }

    @Test
    public void test2(){
        System.out.println("test 2");
    }

    @Test
    public void test3(){
        System.out.println("test 3");
    }

    @AfterAll //전체 테스트를 마치고 종료하기 전에 1회 실행하므로 메서드는 static으로 선언
    static void afterAll(){
        System.out.println("@After All");
    }

    @AfterEach //테스트 케이스를 종료하기 저남다 실행
    public void afterEach(){
        System.out.println("@After Each");
    }

}

```

## @BeforeAll 애너테이션
- 전체 테스트를 시작하기 전에 처음으로 한번만 실행, 
- 예를들면 데이터베이스를 연결해야하거나, 테스트 환경을 초기화 할 때 사용, 
- 전체 테스트 실행주기에서 한 번만 호출되어야하기 때문에 메서드를 static으로 선언해서 사용한다.

## @BeforeEach 애너테이션
- 테스트 케이스를 시작하기 전에 매번 실행합니다.
- 예를들면, 테스트 메서드에서 사용하는 객체를 초기화하거나 테스트에 필요한 갑슬 미리 넣을 때 사용.
- 각 인스턴스에 대해 메서드를 호출해야 하므로 메서드는 static이 아니어야한다.

## @AfterAll 애너테이션
- 전체 테스트를 마치고 종료하기 전에 한번만 실행
- 예를들면, 데이터베이스 연결을 종료할땐, 공통적으로 사용하는 자원을 해제할 때 사용.
- 전체 테스트 실행 주기에서 한번만 호출 되어야하므로 메서드를 static으로 선언해야한다.

## @AfterEach 애너테이션
- 각 테스트 케이스를 종료하기 전 매번 실행한다.
- 예를들면, 테스트 이후에 특정 데이터를 삭제 해야 하는 경우 사용한다.
- @BeforeEach 애너테이션과 마찬가지로 메서드는 static이 아니어야합니다.

## 애너테이션 중심으로 JUnit의 실행 흐름을 살펴보면, @BeforeEach부터 @AfterEach까지 테스트 개수만큼 반복된 결과물을 볼 수 있다.


## 마크다운 테이블 항목 생성방법 예시
| 항목 | 설명 | 가격 |
| :--- | :---: | ---: |
| 왼쪽 정렬 | 가운데 정렬 | 오른쪽 정렬 |
| 기본 기능 | 지원됨 | 무료 |

## JUnit 참고 메서드
| 메서드 이름 | 설명 | 
| :--- | :--- |
| isEqualTo(A) | A 값 같은지 검증 | 
| isNotEqualTo(A) | A 값 다른지 검증 | 
| contains(A) | A 값을 포함하는지 검증 | 
| doesNotContains(A) | A 값을 포함하지 않는지 검증 | 
| startsWith(A) | 접두사가 A인지 검증 | 
| endWith(A) | 접미사가 A인지 검증 | 
| isEmpty() | 비어 있는 값인지 검증 | 
| isNotEmpty() | 비어 있는 값이 아닌지 검증 | 
| isPositive() | 양수인지 검증 | 
| isNegative() | 음수인지 검증 | 
| isGreaterThan(1) | 1보다 큰 값인지 검증 | 
| isLessThan(1) | 1보다 작은 값인지 검증 | 

## @SpringBootTest
- @SpringBootTest 애너테이션은 메인 애플리케이션 클래스에 추가하는 애너테이션인<br>
  @SpringBootApplication이 있는 클래스를 찾고 그 클래스에 포함 되어 있는 빈을 찾은 다음 테스트용 애플리케이션 컨텍스트라는 것을 만든다.

## @AutoConfigureMockMvc
- @AutoConfigureMockMvc는 MockMvc를 생성하고 자동으로 구성하는 애너테이션
- MockMvc는 애플리케이션을 서버에 배포하지 않고도 테스트용 MVC 환경을 만들어 요청 및 전송, 응답 기능을 제공하는 유틸리티 클래스
- 컨트롤러를 테스트 할 때 사용하는 클래스

## @BeforeEach
- 테스트를 실행하기 전에 실행하는 메서드에 적용하는 애너테이션
- 여기서는 MockMvcSetUp()메서드를 실행해 MockMvc를 설정해준다.

## @AfterEach
- 테스트를 실행 한 이후에, 메서드에 적용하는 애너테이션 
- cleanUp()메서드를 실행해 member테이블에 있는 데이터들을 모두 삭제해준다.

``` java
--테스트 자바 예제 소스
package me.shinsunyoung.springbootdeveloper;

import org.junit.jupiter.api.AfterEach;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.ResultActions;
import org.springframework.test.web.servlet.setup.MockMvcBuilders;
import org.springframework.web.context.WebApplicationContext;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@SpringBootTest // 테스트용 애플리케이션 컨텐스트 생성
@AutoConfigureMockMvc //MockMvc 생성 및 자동구성
class TestControllerTest {

    @Autowired
    protected MockMvc mockMvc;

    @Autowired
    private WebApplicationContext context;

    @Autowired
    private MemberRepository memberRepository;

    @BeforeEach //테스트 실행 전 실행하는 메서드
    public void mockMvcSetup() {
        this.mockMvc = MockMvcBuilders.webAppContextSetup(context).build();
    }

    @AfterEach //테스트 실행 후 실행하는 메서드
    public void cleanup() {
        memberRepository.deleteAll();
    }

    @DisplayName("getAllMembers: 아티클 조회에 성공한다.")
    @Test
    public void getAllMembers() throws Exception {
        //given
        final String url = "/test";

        Member savedMember = memberRepository.save(new Member(1L, "홍길동"));

        //when
        //final ResultActions result = mockMvc.perform(get(url).accpet(MediaType.APPLICATION_JSON));

        final ResultActions result = mockMvc.perform(get(url) // 1
                .accept(MediaType.APPLICATION_JSON)); // 2

        // then
        result
                .andExpect(status().isOk())
                .andExpect(jsonPath("$[0].id").value(savedMember.getId()))
                .andExpect(jsonPath("$[0].name").value(savedMember.getName()));
    }
}


```


## JUnit Given-When-Then 패턴
| 메서드 이름 | 설명 | 
| :--- | :--- |
| Given | 멤버를 저장한다. | 
| When | 멤버리스트를 조회하는 API를 호출한다. | 
| Then | 응답 코드가 200 OK이고, 반환받은 값 중에 0번째 요소의 id와 name이 저장된 값과 같은지 확인합니다. | 


## 컨트롤러 테스트 할 부분 생성 및 테스트 관련 작성 소스

```java
package me.shinsunyoung.springbootdeveloper;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
public class QuizController {

    @GetMapping("/quiz")
    public ResponseEntity<String> quiz(@RequestParam("code") int code) {
        switch (code) {
            case 1:
                return ResponseEntity.created(null).body("Created!");
            case 2:
                return ResponseEntity.badRequest().body("Bad Request!");
            default:
                return ResponseEntity.ok().body("OK!");
        }
    }

    @PostMapping("/quiz")
    public ResponseEntity<String> quiz2(@RequestBody Code code) {

        switch (code.value()){
            case 1:
                return ResponseEntity.status(403).body("Forbidden!");
            default:
                return ResponseEntity.ok().body("OK!");
        }
    }
}

record Code(int value) {}

```

## 테스트 컨트롤러 부분

``` java
package me.shinsunyoung.springbootdeveloper;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.ResultActions;
import org.springframework.test.web.servlet.setup.MockMvcBuilders;
import org.springframework.web.context.WebApplicationContext;

import static org.junit.jupiter.api.Assertions.*;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@SpringBootTest
@AutoConfigureMockMvc
class QuizControllerTest {

    @Autowired
    protected MockMvc mockMvc;

    @Autowired
    private WebApplicationContext context;

    @Autowired
    private ObjectMapper objectMapper;

    @BeforeEach
    public void mockMvcSetup() {
        this.mockMvc = MockMvcBuilders.webAppContextSetup(context).build();
    }

    @DisplayName("quiz(): GET /quiz?code=1 이면 응답 코드는 201, 응답 본문은 Created!를 리턴한다.")
    @Test
    public void getQuiz() throws Exception {
        //given
        final String url = "/quiz";

        //when
        //final ResultActions result = mockMvc.perform(get(url)).param("code","1"));
        final ResultActions result = mockMvc.perform(get(url).param("code", "1"));

        //then
        result.andExpect(status().isCreated())
                .andExpect(content().string("Created!"));

    }

    @DisplayName("quiz(): GET /quiz?code=2 이면 응답 코드는 400, 응답 본문은 Bad Request!를 리턴한다.")
    @Test
    public void getQuiz2() throws Exception {

        //given
        final String url = "/quiz";

        //when
        //final ResultActions result = mockMvc.perform(get(url).param("code","2"));
        final ResultActions result = mockMvc.perform(get(url).param("code", "2"));

        //then
        result.andExpect(status().isBadRequest())
                .andExpect(content().string("Bad Request!"));
    }

    @DisplayName("quiz(): POST /quiz에 요청 본문이 {\"value\":1} 이면 응답 코드는 403, 응답본문은 Forbidden!를 리턴한다.")
    @Test
    public void postQuiz13() throws Exception {

        //given
        final String url = "/quiz";

        //when
        final ResultActions result = mockMvc.perform(post(url).contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(new Code(13))));

        result.andExpect(status().isOk()).andExpect(content().string("OK!"));
    }
}
```