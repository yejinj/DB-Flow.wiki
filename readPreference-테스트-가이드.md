### 배경
MongoDB는 기본적으로 Primary 노드에서 읽기/쓰기를 수행하지만, `readPreference` 옵션을 설정하면 Secondary 노드에서도 읽기 작업을 수행할 수 있습니다.
`secondaryPreferred` 옵션은 Secondary에서 읽기를 시도하고, 실패하면 Primary에서 읽도록 구성되어 읽기 부하를 분산할 수 있습니다.

### 목적
* 읽기 요청이 Secondary 노드로 전달되는지 확인합니다.
* Secondary에서도 데이터 읽기가 가능한지 테스트합니다.

### 방법
1. Replica Set이 구성된 MongoDB 환경에서 실행합니다.
2. 테스트 코드가 있는 파일을 다음 명령어로 실행합니다.
```bash
npm test tests/mongodb/readPreference.test.js
```
3. 출력 예시는 다음과 같습니다.
```
PASS  tests/mongodb/readPreference.test.js
Read from secondary using readPreference (XXXX ms)
```
4. 실패할 경우, Secondary가 준비되지 않았거나 설정이 잘못되었을 수 있습니다.