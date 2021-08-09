## 내가 적용해보고 싶은 설정
* `@Transactional(readOnly=true)`로 지정된 메소드에서 나가는 쿼리는 `Slave DB`로만 쿼리가 나가게 설정
* 그 외에 `readOnly=true`로 지정하지 않은 메소드에서 나가는 쿼리는 `Master DB`로만 쿼리가 나가게 설정
* 위와 같이 설정하더라도 `Transactional의 기존 기능`이 정상적으로 동작
* 위와 같이 설정하더라도 `JPA의 기본 동작`에 영향이 없도록 설정
* 추후 고민...

### `변경사항-1` application-prod.properties와 application-dev.properties로 분리
* DB Replication 인프라 구성은 개발 서버의 DB에는 적용하지 않을 예정(Prod, 운영 서버에만 적용)
* 기존 개발서버, 운영서버는 같은 prod properties로 실행하고 있었기 때문에 분리할 필요가 있음

```
### application-prod.properties

### master db
datasource.url=${DATASOURCE_URL}
datasource.username=${DATASOURCE_USERNAME}
datasource.password=${DATASOURCE_PASSWORD}

### slave-1 db
datasource.slave.slave1.name=slave-1
datasource.slave.slave1.url=${SLAVE1_URL}

### slave-2 db
datasource.slave.slave2.name=slave-2
datasource.slave.slave2.url=${SLAVE2_URL}

### sql 로깅 설정
logging.level.org.hibernate.SQL=debug
logging.level.org.hibernate.type=trace
logging.level.org.hibernate.type.descriptor.sql=trace
```

```
### application-dev.properties

datasource.url=${DATASOURCE_URL}
datasource.username=${DATASOURCE_USERNAME}
datasource.password=${DATASOURCE_PASSWORD}
```

### `변경사항-2` 여러 개의 Datasource를 사용하도록 설정, Multi Datasource Configuration
* Spring Boot의 `DataSourceAutoConfiguration`을 사용하면 여러 개의 DataSource를 등록할 수 없다.

### `변경사항-3` 여러 개의 Datasource를 사용하도록 설정, Multi Datasource

