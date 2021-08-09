## 내가 적용해보고 싶은 설정
* `@Transactional(readOnly=true)`로 지정된 메소드에서 나가는 쿼리는 Slave DB에만 쿼리가 나가게 설정
* 위와 같이 설정하더라도 `Transactional의 기존 기능`이 정상적으로 동작
* 위와 같이 설정하더라도 `JPA의 기본 동작`에 영향이 없도록 설정