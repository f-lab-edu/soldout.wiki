# Soldout

## 📌 서비스 설명
크림, 솔드아웃과 같은 경매 서비스를 제공합니다. 사용자는 특정 제품에 대한 구매 입찰가 또는 판매 입찰가를 정하고 등록할 수 있습니다.

## 📌 사용 기술 스택
- Java / Spring Boot / Gradle
- Mybatis
- MySQL / Redis
- Docker
- Elasticsearch

## 📌 ERD
![soldout_v6 0](https://user-images.githubusercontent.com/77563468/173525187-12bd70f0-6211-44d1-a51a-7e032fdbdad9.png)

## 📌 Use Case
**User**
- 사용자는 신규회원일 경우, `회원가입`을 할 수 있다.

- 사용자는 `로그인/로그아웃`을 할 수 있다.

- `로그인`한 사용자만 서비스를 이용할 수 있다.

**Product**
- 사용자는 등록된 `카테고리` 별 `상품 리스트`를 확인할 수 있다.

- 사용자가 `상품 리스트`중 하나의 상품을 선택하면, 해당 상품의 `상세설명 및 거래내역`를 확인할 수 있다.

- `상세설명 및 거래내역`는 특정 상품의 `제품 상세설명`, `최근 거래내역`, `입찰현황`을 확인할 수 있다.

- 제품별로 구매 가능한 사이즈가 상이하다.(`최소 사이즈`, `최대 사이즈`, `사이즈 단위` 등)

- `사이즈` 선택 전엔 `모든 사이즈`의 `최근 거래내역`과 `입찰현황`을 확인할 수 있다.

- 구매의사가 있는 사용자는 희망하는 `사이즈`를 결정하고, 이에 따른 `판매`나 `구매`를 진행할 수 있다.

**Sell**
- `판매`는 `즉시 판매`와 `판매 입찰`로 구분할 수 있다.

  - `즉시 판매`의 경우, `배송지`와 `정산계좌`, `페널티 결제 수단`을 추가 입력해야 한다.

  - `판매 입찰`의 경우, `배송지`와 `정산계좌`, `페널티 결제 수단`과 함께 `판매희망가`과 `입찰 종료일`을 추가로 입력해야 한다.

**Order**
- `구매`는 `즉시 구매`와 `구매 입찰`로 구분할 수 있다.

  - `즉시 구매`의 경우, `배송지`와 `결제수단`을 추가 입력해야 한다.

  - `구매 입찰`의 경우, `배송지`와 `결제수단`과 함께 `구매희망가`, `입찰 종료일`을 추가 입력해야 한다.


**Trade**
- 거래가 성사되는 경우는 다음과 같다.

  - 사용자가 `즉시 구매`를 결정한 경우, 해당 시점에서 가장 낮은 `판매 입찰가`를 등록한 사용자와 매칭시킨다.

  - 사용자가 `즉시 판매`를 결정한 경우, 해당 시점에서 가장 높은 `판매 입찰가`를 등록한 사용자와 매칭시킨다.

- 매칭된 거래 과정은 다음과 같다.

  - 판매자는 해당 제품을 검수 센터에 배송한 이후, 검수과정을 거친다.(검수과정)

  - 검수가 통과되면 검수 센터에서 해당 제품을 구매자의 배송지로 배송한다.(배송중)

  - 구매자는 배송이 시작되면(또는 도착하면) 해당 가격으로 결제를 진행한다.(결제)

  - 판매자는 구매자에게 상품 배송이 시작되면 정산을 진행한다.(정산)

## 📌 Trouble Shooting
**서버 확장에 따른 session 구성 방법에 대한 고민**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project2/troublesShooting/10_sessionStorage.md)를 클릭하세요.
 

**Session을 구성하기 위한 저장소 플랫폼 선정**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project2/troublesShooting/9_sessionPlatform.md)를 클릭하세요.
 

**Docker를 활용한 개발 환경 관리**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project2/troublesShooting/14_docker.md)를 클릭하세요.
 

**GitHub flow를 통한 브랜치 관리**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project2/troublesShooting/15_githubFlow.md)를 클릭하세요.
 

**Github Actions를 활용한 CI 구성**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project2/troublesShooting/4_ci.md)를 클릭하세요.
 

**Elasticsearch 사용한 APM 환경 구성**
> 블로그 글로 이동을 원하시면 [링크](https://kimcno3.github.io/f-lab/2022/06/25/Elasticsearch-%EC%82%AC%EC%9A%A9%ED%95%9C-APM-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%84%B1.html)를 클릭하세요.
 
**변경을 최소화하는 데이터 모델링에 대한 고민**(작성 예정)
> 블로그 글로 이동을 원하시면 [링크]()를 클릭하세요.
 

**Flyway를 활용한 DB 스키마 버전 관리**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project2/troublesShooting/16_flyway.md)를 클릭하세요.
 

**로그인 인증 방식 선정**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project2/troublesShooting/13_loginStrategy.md)를 클릭하세요.
 

**유연한 로그인 인증 방식 변경 설계**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project2/troublesShooting/12_strategyPattern.md)를 클릭하세요.
 

**Layer 의존성 방향에 대한 고민**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project2/troublesShooting/5_cleanArchitecture.md)를 클릭하세요.
 

**예외 처리에 대한 책임 할당의 고민**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project2/troublesShooting/7_exceptionHandler.md)를 클릭하세요.
 

**로그인 검증 처리 로직을 구현**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project2/troublesShooting/11_interceptor.md)를 클릭하세요.
 

**MyBatis 연결을 위한 유연한 구조 변경**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project2/troublesShooting/1_adapterPattern.md)를 클릭하세요.
 

**로그인 회원의 정보를 가져오기 위한 Resolver 구현**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project2/troublesShooting/3_argumentResolver.md)를 클릭하세요.
 

**즉시 구매 기능 구현시 책임 분리 문제**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project2/troublesShooting/6_eventPublisher.md)를 클릭하세요.
 

**DB Replication(복제) 구현**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project2/troublesShooting/8_replication.md)를 클릭하세요.
 

**내부 생성 객체에 대한 테스트**
> 블로그 글로 이동을 원하시면 [링크](https://github.com/kimcno3/resume/blob/main/portfolio/project2/troublesShooting/2_argumentcapture.md)를 클릭하세요.
 