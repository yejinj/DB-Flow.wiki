### 배경
MongoDB는 쿼리 실행 시 데이터 탐색 방법을 결정하는 실행계획(Query Plan)을 수립합니다. 이 테스트는 동일한 데이터에 대해 인덱스 유무에 따른 쿼리 성능과 실행 계획의 차이를 검증합니다.

### 목적
* 인덱스가 없는 경우와 있는 경우의 쿼리 실행 시간을 비교합니다.
* 인덱스 유무에 따라 MongoDB가 선택하는 쿼리 실행 전략(`COLLSCAN` vs `IXSCAN`)을 확인합니다.
* 대용량 데이터(기본 5만 건, 사용자 정의 가능)에서 인덱스가 쿼리 성능에 미치는 영향을 측정합니다.

### 방법
1. Replica Set이 구성된 MongoDB 환경에서 실행합니다.
2. 테스트 코드를 다음 명령어로 실행합니다.
```bash
npm test tests/mongodb/explainIndex.test.js
```
3. 출력 예시는 다음과 같습니다.
```bash
PASS  tests/mongodb/explainIndex.test.js
인덱스 없음: XXXms
인덱스 있음: YYYms
실행 계획 (인덱스 없음): COLLSCAN
실행 계획 (인덱스 있음): IXSCAN
```
4. 테스트 성공 조건:
   - 인덱스가 있는 쿼리의 실행 시간이 더 짧아야 합니다.
   - 인덱스가 없는 경우 `COLLSCAN`, 있는 경우 `IXSCAN`이 사용되어야 합니다.
