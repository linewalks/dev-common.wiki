## 개요

* [lw-jenkins](https://github.com/linewalks/lw-jenkins)를 라이브러리로 이용합니다.
* 각 Repository별로 폴더를 하나씩 만듭니다.
  * 해당 폴더 밑에 용에 따라서 배포, 테스트 등으로 나눕니다.
* **Project Name**
  * Repository Name을 소문자화하고 dash(-)를 underscore(_)로 바꾼 것을 Project Name이라고 칭합니다.
  * 예: LW-Jenkins -> lw_jenkins
* Back-end API Server
  * 내부 자동 배포 (develop, main)
  * 자동 테스트 (모든 branch)
  * 테스트 커버리지 추출 (develop)

### 공통

#### Global Properties 설정
* 새로 Jenkins 세팅할때만 해당
* Manage Jenkins > Configure System > Global properties
  * DOCKER_REGISTRY_URL
  * 내부 도커 레지스트리 URl 설정 예: `http://192.168.0.21:5000`

#### Folder Properties 설정
* 해당 Folder > Configure > Folder Properties

* REPO_URL
  * 해당 프로젝트의 repository URL

#### 라이브러리 import
```groovy
@Library('Google-Chat-Notification') _gcn
@Library('lw-jenkins') _lw
```

### Back-end API Server

#### 공통 설정

##### Config files
* {ProjectName}_{branch}.cfg
  * API 실행시 사용할 cfg 파일
* {ProjectName}_{branch}.test.cfg
  * test용 cfg가 필요하다면 설정
  * 현재 branch는 develop만 가능
* pytest_{branch}.ini
  * test용 pytest.ini가 필요하다면 설정
  * 현재 branch는 develop만 가능
* Dockerfile
  * Docker build 시 사용할 도커파일
  * 소스코드를 복사하는 경로는 `src`로 고정
```dockerfile
COPY src/requirements.txt .
COPY src .
```

* docker-compose.{ProjectName}.yml
  * docker-compose.yml 파일
  * 파일 내에 `${IMAGE_NAME}` 변수를 이용해 빌드된 것을 자동으로 활용할 수 있게 작성

```yml
clue_connect:
  container_name: ${IMAGE_NAME}
  image: "${IMAGE_NAME}:latest"
  entrypoint: bash bin/run_server.sh
```

##### Credentials
* google_chat_bot_url
  * 알림이 갈 구글 챗 봇 정보

#### 내부 자동 배포
##### Folder Properties
* REMOTE_HOST_MAIN, REMOTE_HOST_DEVELOP
  * 배포될 HOST 주소
  * 여러 REPO를 묶어서 상위 폴더에서 설정 가능
* REMOTE_PROJECT_FOLDER_MAIN, REMOTE_PROJECT_FOLDER_DEVELOP
  * 배포될 HOST의 작업 주소
  * 여러 REPO를 묶어서 상위 폴더에서 설정 가능

##### Credentials
* remote-host-ssh-main, remote-host-ssh-develop
  * 내부 자동 배포시, 사용할 ssh 계정 정보

##### Jenkinsfile
```groovy
node {
  backend.autoDeployInternal('Repository Name')
}
```

#### 외부 배포 (ssh)

##### Folder Properties
* REMOTE_HOST_{DeployName}
  * 배포될 HOST 주소
  * 여러 REPO를 묶어서 상위 폴더에서 설정 가능
* REMOTE_PROJECT_FOLDER_{DeployName}
  * 배포될 HOST의 작업 주소
  * 여러 REPO를 묶어서 상위 폴더에서 설정 가능

##### Credentials
* remote-host-ssh-{repoName}
  * 배포시, 사용할 ssh 계정 정보

##### Jenkinsfile
```groovy
@Library('Google-Chat-Notification') _gcn
@Library('lw-jenkins') _lw
node {
  backend.deployExternal('Repository Name', 'DeployName like ncloud') 
}
```

#### 테스트 커버리지 추출
```groovy
node {
  backend.testCoverage(
    'Repository Name'
    'develop',    // Branch 이름
    false,        // test cfg 필요 여부
    true          // pytest.ini 필요 여부
  )
}
```