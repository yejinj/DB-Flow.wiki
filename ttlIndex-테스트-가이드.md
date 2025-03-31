### 배경
MongoDB는 일정 시간이 지난 문서를 자동으로 삭제하기 위해 시간 기반 만료(TTL) 인덱스를 제공합니다. 이는 로그, 임시 세션 데이터 등 유효 기간이 명확한 데이터를 자동으로 관리할 때 유용합니다.

### 목적
* expireAfterSeconds 옵션을 사용해 TTL 인덱스가 정상적으로 생성되는지 확인합니다.
* 인덱스 설정 값이 기대대로 적용되었는지 검증합니다.

### 방법
1. Replica Set이 구성된 MongoDB 환경에서 실행합니다.
2. 테스트 코드가 있는 파일을 다음 명령어로 실행합니다.
```bash
npm test tests/mongodb/ttlIndex.test.js
```
3. 출력 예시는 다음과 같습니다.
```
PASS  tests/mongodb/ttlIndex.test.js
TTL index is correctly created (XXXX ms)
```
4. 실패할 경우, 컬렉션이 이미 존재하거나 인덱스가 덮어쓰기 안 되었을 수 있습니다.

### 옵션 설정
```
expireAfterSeconds: 5
```
* 생성된 시점부터 5초가 지나면 해당 문서가 자동 삭제됩니다.
* TTL 인덱스는 백그라운드 프로세스로 작동하며, 정확한 삭제 시간은 보장되지 않습니다.