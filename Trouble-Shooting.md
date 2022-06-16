## 📌 핵심 트러블 슈팅
- **Redis 활용 시 Scale Up vs Scale Out(작성 예정)**
<br>[상세설명]()

## 📌 기타 트러블 슈팅
- **로그인 인증 방식 선정** 
<br>[상세설명](https://velog.io/@kimcno3/%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EC%9D%B8%EC%A6%9D-%EB%B0%A9%EC%8B%9D-%EC%84%A0%EC%A0%95)

- **유연한 로그인 인증 방식 변경 설계**
<br>[상세설명](https://velog.io/@kimcno3/%EC%9C%A0%EC%97%B0%ED%95%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EC%9D%B8%EC%A6%9D-%EB%B0%A9%EC%8B%9D-%EB%B3%80%EA%B2%BD-%EC%84%A4%EA%B3%84)

- **로그인 검증 처리 로직을 구현한 방법**
<br>[상세설명](https://velog.io/@kimcno3/%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B2%80%EC%A6%9D-%EA%B8%B0%EB%8A%A5-%EA%B5%AC%ED%98%84)

***
### 추후 정리 예정 트러블 슈팅

- **레이어간 의존성 방향**
  - 레이어드 아키텍쳐의 기본 컨셉
  - 안에서 밖으로 의존되는 구조는 좋지 않다.
<br>[상세설명]()

- **예외처리에 대한 책임을 서비스 레이어에 둔 이유**
  - 비즈니스 로직에서 발생하는 예외이냐 아니냐
<br>[상세설명]()

- **`Mapper` 인터페이스를 직접 `service`에 주입시키지 않은 이유**
  - 컴포지션
  - 어뎁터 패턴
<br>[상세설명]()

- **로그인 회원의 정보를 가져오기 위한 리졸버 구현**
  - mapper에 대한 의존성을 제거
  - 조회시마다 추가적인 db의 접속이 발생하기 때문에
<br>[상세설명]()

- EventPublisher & Listener 사용
  - 이유 : 객체들 간의 책임 구분을 명확히 하기 위해
  - 특히 order와 sale의 상태를 update하기 위한 메서드

- @Captor 어노테이션 활용
  - builder로 생성된 dto 객체의 생성 여부를 확인할 수 있음