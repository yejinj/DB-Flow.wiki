### 목적
개발자가 Github 저장소에 코드를 푸시하면, Jenkins가 이를 자동으로 감지하여 다음 파이프라인을 시행합니다.
- Docker 이미지 빌드
- 테스트 실행
- Slack으로 결과 알림 전송     
이 과정을 통해 수동 배포 없이 자동화된 배포 파이프라인을 구축할 수 있습니다.

### 준비사항
* Jenkins 서버 설치 및 환경설정
* Docker 설치
* Github 저장소 접근 권한 및 자격증명 등록
* Slack Webhook URL 발급 및 등록

### 방법
1. 저장소 클론
```
git clone https://github.com/yejinj/docker-jenkins.git
cd docker-jenkins
```
2. Jenkins 파이프라인 설정
"Pipeline script from SCM" 옵션을 선택해 Git 저장소에서 Jenkinsfile을 불러오도록 설정합니다.
3. GitHub Webhook 연동
GitHub 저장소에서 Jenkins와의 자동 연동을 위해 Webhook을 설정합니다.
4. Docker 이미지 자동 빌드
* 코드 푸시 시 Jenkins가 자동으로 Docker 이미지를 빌드합니다.
* 빌드된 이미지는 Docker 레지스트리에 자동 푸시됩니다.
5. Slack 알림 설정
* Slack Webhook URL을 발급받습니다.
* Jenkins 자격증명에 등록합니다.
* 파이프라인 성공/실패 시 Slack으로 자동 알림을 발송합니다.

Slack 알림 메시지 예시는 다음과 같습니다.
* 빌드 성공
```
빌드 #1 성공
- 리포트 경로: http://{Jenkins서버주소}/job/docker-jenkins%20Pipeline/1/artifact/results/perf_report.html
```
* 빌드 실패
```
빌드 #2 실패
- 콘솔 로그: http://{Jenkins서버주소}/job/docker-jenkins%20Pipeline/2/console
```