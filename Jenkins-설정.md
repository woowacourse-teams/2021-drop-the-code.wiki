## 2. Jenkins 설정

### Jenkins 관리
* Jenkins Global 설정은 Jenkins 홈에서 **Jenkins 관리**에서 설정
<img width="1430" alt="스크린샷 2021-07-23 오후 11 05 15" src="https://user-images.githubusercontent.com/32974201/126793911-9577c8f3-4902-47bc-b993-6abb0c0a4805.png">

* 아래 Jenkins Job의 **구성**이랑 헷갈리면 안됨
* 아래 Job의 **구성**은 나중에 job을 생성했을때 오직 그 job에만 적용되는 설정
* **jenkins 관리**는 모든 job의 공통적으로 적용되는 global 설정
<img width="861" alt="스크린샷 2021-07-23 오후 11 08 06" src="https://user-images.githubusercontent.com/32974201/126794349-8c39037c-cf32-4d72-b3b8-bf252841aea4.png">

### Jenkins 관리 자주 사용하는 설정 3가지
<img width="1075" alt="스크린샷 2021-07-23 오후 11 51 37" src="https://user-images.githubusercontent.com/32974201/126800210-ac686e25-2909-437c-acd3-259fde7c1017.png">

### 시스템 설정
#### Github Credential
* github credential은 private repository를 clone 한다거나 github 계정 인증이 필요한 기능을 할 때 필요함
* Name - Credential 구분하기 위한 Name
* API URL - Github Server URL 일반적으로 default 값 사용 (https://api.github.com)

> Pair of GitHub token and server URL. If no custom URL is specified, then the default api.github.com will be used. If your Jenkins uses multiple repositories that are spread across different user accounts, you can list them all here as separate configurations.
* Manage hook 옵션 - github webhook을 하고 싶으면 true 지정

<img width="1087" alt="스크린샷 2021-07-23 오후 11 57 25" src="https://user-images.githubusercontent.com/32974201/126800992-6d2b1353-f9d4-4fab-917c-4bdf26a454b0.png">

#### Credential
<img width="1087" alt="스크린샷 2021-07-23 오후 11 57 25" src="https://user-images.githubusercontent.com/32974201/126804049-fb59dc8c-6e93-4fa8-893c-f81fd714cf91.png">
<img width="1064" alt="스크린샷 2021-07-24 오전 12 06 30" src="https://user-images.githubusercontent.com/32974201/126802001-fa8bb261-3e2d-46fe-a897-dccd92271ed3.png">

* Username - github username
* password - github password 또는 따로 만든 secret key
* ID - github ID

#### secret text 사용 자제
* 보안 때문에 추가를 해도 Global로 사용할 수 없음
<img width="1075" alt="스크린샷 2021-07-24 오전 12 06 48" src="https://user-images.githubusercontent.com/32974201/126802052-90a06947-903a-4198-a6b3-29ef7aaaadec.png">



### Plugin 관리
* Jenkins 기본 기능이 제공하지 않는 추가적인 작업을 하고 싶을 때 사용
<img width="1089" alt="스크린샷 2021-07-24 오전 12 31 24" src="https://user-images.githubusercontent.com/32974201/126805529-aef3d6e7-a163-4701-985f-73bc66661159.png">


### 내가 사용하는 Plugin
#### Publish over SSH
* Jenkins에서 빌드한 파일을 ssh 통신을 통해 외부 서버로 이동시키거나 외부 서버에서 빌드 파일에 대한 실행 작업을 할 때 사용
* Plugin 설치 이후에 **Jenkins 관리**에서 private key, 외부 서버 접속 주소 등 추가적인 정보 입력이 필요함
* 아래 링크에 설명대로만 하면 너무 잘됨 
* 참조 링크 -https://goddaehee.tistory.com/259

#### GitHub Pull Request Builder
* PR에 대한 빌드나 테스트를 미리 진행하여 Branch Merge 이전에 코드에 이상이 없는지 확인할 수 있음 개꿀~!
* 위 Plugin과 비슷하게 **Jenkins 관리**에서 추가적인 정보 입력이 필요함
* 아래 링크에 설명대로만 하면 너무 잘됨 
*  참조 링크 - https://taetaetae.github.io/2020/09/07/github-pullrequest-build/

### Credential 관리
* 위에서 생성한 Credential 삭제는 여기서만 할 수 있음
> github id에 대해 한 개의 credential만 추가할 수 있는데 잘못 생성한 경우 여기서 삭제 후 다시 생성하면 된다!
<img width="1055" alt="스크린샷 2021-07-24 오전 12 32 06" src="https://user-images.githubusercontent.com/32974201/126805706-19d75861-de66-4ada-825c-3e884fdeb4fe.png">


