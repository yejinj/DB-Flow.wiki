### 배경
MongoDB Replica Set 환경에서는 Primary 노드가 다운되거나 강제로 내려갈 경우, 자동으로 새로운 Primary를 선출하는 Failover 과정이 발생합니다. 본 테스트는 강제 StepDown을 통해 Primary가 변경되는지를 확인합니다.

### 목적
Primary 노드를 수동으로 내려 새 election을 유도하고, 새로운 Primary가 선출되는지 검증합니다.
장애 상황에서도 Replica Set이 정상적으로 동작하는지 확인합니다.

### 방법
1. Replica Set이 구성된 MongoDB 환경에서 실행합니다.
2. 테스트 코드가 있는 파일을 다음 명령어로 실행합니다.
```bash
npm test tests/mongodb/failover.test.js
```
3. 출력 예시는 다음과 같습니다.
```
Original primary: mongo1:27017
Stepping down primary
Primary stepped down, connection closed as expected
New primary: mongo2:27017
PASS  tests/mongodb/failover.test.js
Replica set failover triggers new primary election (manual) (XXXX ms)
```
4. 실패할 경우, stepDown이 정상적으로 처리되지 않았거나, 재접속 타이밍이 맞지 않을 수 있습니다.

### 옵션
```js
replSetStepDown: 60, force: true
```
   * 현재 Primary를 강제로 내려 60초동안 선출 불가 상태로 만듭니다.
   * force 옵션으로 클라이언트 연결 여부와 관계없이 실행합니다.