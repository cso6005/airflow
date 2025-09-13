# architecture
- DAG Directory
- scheduler
- executor
- worker
- emta database
- webserver


## 추천/비추천 
- not Data processing framework
  - 자체가 처리 도구가 아님, 해당 일을 지휘하는 개념.
- not real time streaming solution
  - 배치 일정에 따라 작동하지 실시간 데이터 처리를 위해 설게 된 게 아니.ㅁ
  - 데이터 이벤트에 기반해 계획할 순 있지만 스트리밍이 아님.
- not data storage system, data warehouse
- 종속성이 적은 단순한 선형적인 워크플로우라면 과할 수 있으.ㅁ
  - airflow 의 강점은 복잡한 의존성과 병렬화를 관리하는데 서 오는데 간단한 워크플로우라면 과하다.

- high-frequency, sub-minute scheduling
- processing larage datasets directly

- airflow는 주로 데이터 워크플로우 관리와 배치 작업에 최적화된 도구로, 짧은 간격으로 자주 실행되는 작업 비추천
  - 상대적으로 긴 주기의 배치 작업을 효과적으로 처리하는 데 적합.
    - 분, 시간, 일 간격으로 움직이는 작업
  - 잦은 주기의 작업은 오히려 성능 저하, 자원 낭비 그리고 예기치 않은 문제를 유발할 수 있음.
  - 대체 : kafka, flink or spark streaming, celery


## dag programing
1. 물리적 task 정하기
   - ex. 테이블 생성
2. task description 정의
   - ex. 테스트용이기에 SQLite 로 진행.
3. operator 정하기
   - ex. SqliteOperator


# command

- 계정 설정
  - Airflow Docker 이미지는 admin권한을 가진 airflow라는 사용자를 기본적으로 생성
    - airflow/airflow
  - -u 다음에 아이디, -p 다음에는 비번 (나는 둘 다 그냥 admin이라고 함), -f 다음에는 본인이 사용할 이름, -l 다음에는 성, 마지막 부분에는 이메일을 쓴다.```

```
airflow users create -u so-admin -p admin -f FIRST_NAME -l LAST_NAME -r Admin -e admin@admin.com
```

- start webserver
```
airflow webserver -p 8080
```

- start scheduler
```
airflow scheduler
```
