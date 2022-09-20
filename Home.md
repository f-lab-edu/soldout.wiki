## 📌 서비스 설명
soldout 최근 신발과 같은 의류에 대한 리셀 문화가 유행하면서 크림, 솔드아웃처럼 많은 인기를 얻고 있는 경매 서비스를 제공하기 위한 API 서버를 구현한 프로젝트입니다. 사용자는 특정 제품에 대한 구매 입찰가 또는 판매 입찰가를 정하고 등록할 수 있습니다.

## 📌 사용 기술 스택
- Java / Spring Boot / Gradle
- Mybatis
- MySQL / Redis / Flyway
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
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/06/20/%EC%84%9C%EB%B2%84-%ED%99%95%EC%9E%A5%EC%97%90-%EB%94%B0%EB%A5%B8-session-%EA%B5%AC%EC%84%B1-%EB%B0%A9%EB%B2%95%EC%97%90-%EB%8C%80%ED%95%9C-%EA%B3%A0%EB%AF%BC.html)

**Docker를 활용한 개발 환경 관리**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/06/22/Docker%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EA%B4%80%EB%A6%AC.html)

**Github Actions를 활용한 CI 구성**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/06/24/Github-Actions%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-CI-%EA%B5%AC%EC%84%B1.html)

**Session을 구성하기 위한 저장소 플랫폼 선정**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/06/21/Session%EC%9D%84-%EA%B5%AC%EC%84%B1%ED%95%98%EA%B8%B0-%EC%9C%84%ED%95%9C-%EC%A0%80%EC%9E%A5%EC%86%8C-%ED%94%8C%EB%9E%AB%ED%8F%BC-%EC%84%A0%EC%A0%95.html)

**GitHub flow를 통한 브랜치 관리**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/06/23/GitHub-flow%EB%A5%BC-%ED%86%B5%ED%95%9C-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EA%B4%80%EB%A6%AC.html)

**MyBatis 연결을 위한 유연한 구조 변경**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/07/02/MyBatis-%EC%97%B0%EA%B2%B0%EC%9D%84-%EC%9C%84%ED%95%9C-%EC%9C%A0%EC%97%B0%ED%95%9C-%EA%B5%AC%EC%A1%B0-%EB%B3%80%EA%B2%BD.html)

**DB Replication(복제) 구현**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/07/05/DB-Replication-%EC%A0%81%EC%9A%A9.html)

**스키마 변경을 최소화하는 데이터 모델링에 대한 고민**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/07/07/%EC%8A%A4%ED%82%A4%EB%A7%88-%EB%B3%80%EA%B2%BD%EC%9D%84-%EC%B5%9C%EC%86%8C%ED%99%94%ED%95%98%EB%8A%94-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EB%AA%A8%EB%8D%B8%EB%A7%81%EC%97%90-%EB%8C%80%ED%95%9C-%EA%B3%A0%EB%AF%BC.html)

**JUnit5, Mockito를 활용한 효율적인 단위 테스트**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/07/08/JUnit5,-Mokito%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%ED%9A%A8%EC%9C%A8%EC%A0%81%EC%9D%B8-%EB%8B%A8%EC%9C%84-%ED%85%8C%EC%8A%A4%ED%8A%B8.html)


**내부 생성 객체에 대한 테스트**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/07/06/%EB%82%B4%EB%B6%80-%EC%83%9D%EC%84%B1-%EA%B0%9D%EC%B2%B4%EC%97%90-%EB%8C%80%ED%95%9C-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EB%B0%A9%EB%B2%95-%EA%B5%AC%EC%84%B1.html)

**Elasticsearch 사용한 APM 환경 구성**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/06/25/Elasticsearch-%EC%82%AC%EC%9A%A9%ED%95%9C-APM-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%84%B1.html)

**Flyway를 활용한 DB 스키마 버전 관리**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/06/26/Flyway%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-DB-%EC%8A%A4%ED%82%A4%EB%A7%88-%EB%B2%84%EC%A0%84-%EA%B4%80%EB%A6%AC.html)

**로그인 인증 방식 선정**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/06/27/%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EC%9D%B8%EC%A6%9D-%EB%B0%A9%EC%8B%9D-%EC%84%A0%EC%A0%95.html)

**유연한 로그인 인증 방식 변경 설계**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/06/28/%EC%9C%A0%EC%97%B0%ED%95%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EC%9D%B8%EC%A6%9D-%EB%B0%A9%EC%8B%9D-%EB%B3%80%EA%B2%BD-%EC%84%A4%EA%B3%84.html)

**Layer 의존성 방향에 대한 고민**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/06/29/Layer-%EC%9D%98%EC%A1%B4%EC%84%B1-%EB%B0%A9%ED%96%A5%EC%97%90-%EB%8C%80%ED%95%9C-%EA%B3%A0%EB%AF%BC.html)

**예외 처리에 대한 책임 할당의 고민**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/06/30/%EC%98%88%EC%99%B8-%EC%B2%98%EB%A6%AC%EC%97%90-%EB%8C%80%ED%95%9C-%EC%B1%85%EC%9E%84-%ED%95%A0%EB%8B%B9%EC%9D%98-%EA%B3%A0%EB%AF%BC.html)

**로그인 검증 처리 로직을 구현**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/07/01/%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B2%80%EC%A6%9D-%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84.html)

**로그인 회원의 정보를 가져오기 위한 Resolver 구현**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/07/03/%EB%A1%9C%EA%B7%B8%EC%9D%B8-%ED%9A%8C%EC%9B%90-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C%EB%A5%BC-%EC%9C%84%ED%95%9C-Resolver-%EA%B5%AC%ED%98%84.html)

**즉시 구매 기능 구현시 책임 분리 문제**
> ➡️ [상세설명](https://kimcno3.github.io/f-lab/2022/07/04/%EC%A6%89%EC%8B%9C-%EA%B5%AC%EB%A7%A4-%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84%EC%8B%9C-%EC%B1%85%EC%9E%84-%EB%B6%84%EB%A6%AC-%EB%AC%B8%EC%A0%9C.html)