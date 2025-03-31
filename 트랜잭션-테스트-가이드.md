### 배경
MongoDB는 쿼리를 실행할 때 어떤 방식으로 데이터를 탐색할지 결정하는 실행계획(Query Plan)을 수립합니다. 본 테스트에서는 이 과정에서 성능에 영향을 주는 요소 중 하나인 "인덱스 사용 여부"를 탐색합니다.

### 목적
* 인덱스가 존재하지 않는 컬렉션에 대해 쿼리 실행 시 `COLLSCAN`이 발생하는지 확인합니다.
* 쿼리 실행 시 MongoDB가 어떤 전략을 사용했는지 분석합니다.

### 방법
1. Replica Set이 구성된 MongoDB 환경에서 실행합니다.
2. 테스트 코드가 있는 파일을 다음 명령어로 실행합니다.
```bash
npm test tests/mongodb/explainIndex.test.js
```
3. 출력 예시는 다음과 같습니다.
```bash
PASS  tests/mongodb/explainIndex.test.js
Query uses COLLSCAN without index (XXXX ms)
```
4. 실패할 경우, 쿼리가 인덱스를 사용했거나 컬렉션/데이터 상태가 초기와 달라졌을 가능성이 존재합니다.