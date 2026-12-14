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
