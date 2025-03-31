### 배경
MongoDB는 데이터를 쓸 때 어떤 노드까지 반영되었는지 보장하기 위해 Write Concern 옵션을 사용합니다.
`majority` 옵션을 설정하면 과반수 이상의 노드에 쓰기가 반영될 때에만 처리됩니다.

### 목적
* `writeConcern: "majority"` 옵션으로 작성된 데이터가 과반수 노드에 성공적으로 반영되는지 확인합니다.
* 쓰기 시도에서 오류가 발생하는지를 감지합니다.

### 방법
1. Replica Set이 구성된 MongoDB 환경에서 실행합니다.
2. 테스트 코드가 있는 파일을 다음 명령어로 실행합니다.
```
npm test tests/mongodb/writeConcern.test.js
```
3. 출력 예시는 다음과 같습니다.
```bash
PASS  tests/mongodb/writeConcern.test.js
Write with majority writeConcern (XXXX ms)
```

### 옵션
```
writeConcern: {
  w: 'majority',
  wtimeout: 3000
}
```
- w: 'majority': 복제본 중 과반수 노드에 쓰기가 반영되어야 성공으로 간주됩니다.
- wtimeout: 해당 시간이 초과되면 실패로 간주됩니다. (단위: 밀리초)