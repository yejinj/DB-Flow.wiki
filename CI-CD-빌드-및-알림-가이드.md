이 문서는 제공된 GitHub 저장소를 이용하여, 개발자의 코드 변경 시 자동으로 도커 이미지를 빌드하고 테스트를 수행한 뒤 결과를 Slack으로 알림 받는 방법을 안내합니다.
<br><br>
### 준비사항
- Jenkins 서버 설치 및 환경설정 완료
- Docker, Docker Compose 설치 완료
- Slack Webhook URL 생성 완료
- GitHub 접근 권한 및 Jenkins Credential 설정 완료
<br><br>
### 1단계. 저장소 클론
제공된 저장소를 로컬 혹은 Jenkins 서버로 복제합니다.
```bash
git clone https://github.com/yejinj/docker-jenkins.git
```

저장소의 루트 디렉토리로 이동합니다.
```bash
cd docker-jenkins
```
<br><br>
### 2단계. 파이프라인 설정
Jenkins에서 파이프라인을 만들어 GitHub 의존성을 추가합니다.   
1. Jenkins 접속 후, 좌측 메뉴의 새 아이템 만들기를 선택합니다.
2. 새로운 파이프라인 타입의 아이템을 만들어 하단 설정을 추가합니다.
   - Pipeline script from SCM
   - SCM : Git
   - Repository URL: 해당 Git 레포 추가
   - GitHub Credential 선택
   - 빌드 트리거할 브랜치 결정
   - 스크립트 경로 지정

<br><br>
### 3단계. GitHub Webhook 연결

GitHub에서 코드 변경 시 Jenkins 파이프라인이 자동으로 실행되도록 설정합니다.

1. GitHub에서 해당 저장소로 이동하여 웹훅을 추가합니다.
2. 설정을 다음과 같이 입력합니다.
   * Payload URL: `http://{Jenkins서버주소}:8081/github-webhook/`
   * Content type: `application/json`

이제 GitHub에서 코드를 푸시하면 Jenkins가 자동으로 파이프라인을 실행하게 됩니다.

<br><br>
### 4단계. 이미지 빌드 자동화

이제 Jenkins가 GitHub의 코드 변경을 감지하면 자동으로 Docker 이미지를 빌드합니다.   
빌드된 이미지는 Docker 레지스트리에 자동으로 푸시됩니다.
해당 빌드 과정에서 별도의 수동 작업이 요구되지 않습니다.

<br><br>
### 5단계. Slack 연동 알림 설정
빌드 결과는 자동으로 Slack에 메시지를 보내 확인 가능합니다.

1. Slack에서 웹훅을 설정하고 URL을 발급받습니다.
2. Jenkins의 자격증명에 발급받은 URL을 저장합니다.
3. 파이프라인 빌드 성공/실패 시 Slack 메시지가 자동 전송되는 것을 확인합니다.

### 알림 메시지 예시

- 빌드 성공
  ```
  빌드 #73 성공
  - 리포트 경로: http://{Jenkins서버주소}/job/docker-jenkins%20Pipeline/73/artifact/results/perf_report.html
  ```

- 빌드 실패
  ```
  빌드 #74 실패
  - 콘솔 로그: http://{Jenkins서버주소}/job/docker-jenkins%20Pipeline/74/console
  ```

---

자세한 설정과 테스트 실행 방법은 다음 가이드를 참고해주세요. <br>
다음 가이드: [데이터베이스 테스트 가이드](데이터베이스-테스트-가이드)