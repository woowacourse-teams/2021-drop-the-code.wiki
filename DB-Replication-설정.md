### 인프라 구성
![스크린샷 2021-08-09 오후 3 35 17](https://user-images.githubusercontent.com/32974201/128668045-6c8b8438-b9cd-4322-88ed-21f690b0a2a6.png)

### 구성 방법
* ProductionDB 인스턴스를 이미지화 -> AMI
* AMI를 사용하여 Slave-1, Slave-2를 띄운다.
* 아래 Replication 설정을 해준다.
  * [Replication 설정](https://ykarma1996.tistory.com/83)
  * Slave-1은 server-id=2
  * Slave-2는 server-id=3

### 구성 확인

### 이미지화를 하면서 Mysql UUID를 변경해줘야함
