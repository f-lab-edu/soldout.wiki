
## 📌 서비스 설명
해당 어플리케이션이 어떤 서비스를 제공하는지 간단한 설명 작성(예정)

## 📌 사용 기술 스택
- Java / Spring Boot / Gradle
- Mybatis / JPA(예정)
- MySQL / Redis(예정)
- Docker

## 📌 ERD
![soldout_v4 0](https://user-images.githubusercontent.com/77563468/171991435-de8ab75e-845f-4a3c-a3b7-90415e8aaa7f.png)

## 📌 Use Case
[상세설명](https://github.com/f-lab-edu/soldout/wiki/Use-Case)

## 📌 API 명세

## 📌 Trouble Shooting(작성 예정)
- 로그인 인증 방식을 토큰 방식이 아닌 세션/쿠키 방식을 선택한 이유
    - `HttpSession` 객체의 선언 방법에 따른 생성
    - 로그인 검증 처리 로직을 구현한 방법 → `HadlerInterCeptor`를 선택 & `AOP`를 선택하지 않은 이유
- 레이어드 아키텍처에 대한 견해
    - 예외처리에 대한 책임을 서비스 레이어에 둔 이유
    - `Mapper`를 직접 `service`에 주입시키지 않은 이유
