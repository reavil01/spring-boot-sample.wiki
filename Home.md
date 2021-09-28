Welcome to the spring-boot-sample wiki!

- Json 변환 방법 [6754979](https://github.com/reavil01/spring-boot-sample/commit/6754979cfa7d7f8167af6010a60d0ebc86fe4df5)
  - final 인 멤버변수에 대해서는 생성자를 통해 초기화를 요구, 하지만 json -> obj 변환 하려면 기본 생성자를 요구(jackson)하는 문제 발생
  - 생성자 인자에 @JsonProperty 를 붙여주면 기본 생성자(빈 생성자)를 만들지 않아도 json -> object 변환에 문제가 없음