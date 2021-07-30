# 배포 자동화
### 서버 환경
* Ubuntu 18.04
* EC2 t2.medium 100GB

## 1. Jenkins 설치
#### jenkins 설치를 위해 repository key 등록
```
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
```
#### 서버의 sources.list에 Jenkins 패키지 저장소를 추가
```
sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > \
    /etc/apt/sources.list.d/jenkins.list'
```
#### 패키지 인덱스 정보 업데이트
```
sudo apt-get update
```

#### Java JDK 8 설치
```
sudo apt-get install -y openjdk-8-jdk
```

#### Jenkins 패키지 설치
```
sudo apt-get install -y jenkins
```

#### Jenkins 설치 확인
```
sudo service jenkins status
```
* Active: active 라면 정상 구동 중
<img width="722" alt="스크린샷 2021-07-24 오전 12 43 37" src="https://user-images.githubusercontent.com/32974201/126807357-6e678890-17a6-428b-b521-cb99bf80ae6f.png">

## Jenkins Web
#### http://{인스턴스 public ip}:8080 접속
<img width="984" alt="스크린샷 2021-07-23 오후 10 47 29" src="https://user-images.githubusercontent.com/32974201/126791222-84dc0bc2-5cd0-4e36-8cd1-db5ef4629ffa.png">

#### initial password 확인
```
sudo vim /var/lib/jenkins/secrets

initialAdminPassword 선택
```
#### initialAdminPassword  입력
<img width="981" alt="스크린샷 2021-07-23 오후 10 52 48" src="https://user-images.githubusercontent.com/32974201/126791895-83ae22c8-357a-46c6-9fa1-31b90a37bc68.png">

#### 플러그인 설치
* 권장 설치 선택
<img width="977" alt="스크린샷 2021-07-23 오후 10 54 33" src="https://user-images.githubusercontent.com/32974201/126792148-5280885d-35ed-4b91-b14e-6883ab7faa01.png">

#### 설치
<img width="970" alt="스크린샷 2021-07-23 오후 10 55 37" src="https://user-images.githubusercontent.com/32974201/126792304-1d4ec19f-f834-4d3c-807d-61bb0a7aa03c.png">

#### 초기 계정 정보 입력
* 계속 Jenkins 로그인을 위해 사용하는 정보
  * 계졍명 - id
  * 암호 - password
  * 이름, 이메일 - 중요하지 않음
<img width="980" alt="스크린샷 2021-07-23 오후 10 59 05" src="https://user-images.githubusercontent.com/32974201/126792758-2e77b39c-5ebc-4a70-8fba-738fb01ee3b6.png">

#### 접속 포트 지정
* 현재 주어진 보안그룹에 모든 ip에서 접속할 수 있는 포트는 80, 8080, 8888, 8000포트밖에 없음
* 기억하기 쉽게 일단 8080으로 지정
* 나중에 보안그룹을 직접 편집할 기회가 있다면 8080포트에 대한 ip 허용을 관리자 ip만 지정하는 것이 좋다
* 나중에 github webhook을 사용할거라면 github이 명시한 특정 ip에 대한 허용도 지정해야 한다.
* github-public-ip-list : https://api.github.com/meta
<img width="978" alt="스크린샷 2021-07-23 오후 11 00 51" src="https://user-images.githubusercontent.com/32974201/126793071-13b1ad5d-ecb4-4599-9d07-37e364c50c33.png">

#### 시작!
<img width="962" alt="스크린샷 2021-07-23 오후 11 02 53" src="https://user-images.githubusercontent.com/32974201/126793346-fc41f069-0454-42ed-b184-d50b27dcfe76.png">

#### 설치 완료
* jenkins 할아버지가 보인다면 설치 완료!
<img width="1426" alt="스크린샷 2021-07-23 오후 11 03 15" src="https://user-images.githubusercontent.com/32974201/126793389-e5f76fb6-8292-44d6-8171-9444636acaa6.png">

* [2. Jenkins 설정](https://github.com/woowacourse-teams/2021-drop-the-code/wiki/Jenkins-%EC%84%A4%EC%A0%95)