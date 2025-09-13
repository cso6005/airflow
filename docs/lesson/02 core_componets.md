# 1. Dag
- Directed Acyclic Graph
    - no cycle 
- 실행하고자 하는 모든 작업의 잡합으로 관계와 종속성을 반영하는 방식으로 조직ㅚ어 있음.
- 워플로우의 전체 구조를 정의. 순서로 완료하는 모든 작업이 나열됨.


## DAG Directory
- 코드로 작성된 DAG 파일을 저장하는 공간
- 기본적으로 $AIRFLOW_HOME/dags/ 가 DAG Directory로 설정
- DAG을 작성한 후 DAG Directory에 저장하면, Airflow Scheduler가 주기적으로 DAG Directory를 스캔한후 DAG을 파싱. 이 때 DAG 인스턴스만 파싱해가므로, 사실 DAG 그 자체가 아니라, DAG을 구성에 사용할 다른 코드들(Custom Operator나 기타 Python Code들)을 이 안에 넣어도 무방.
- DAG Directory 내부가 여러 디렉터리로 구성되어 있어도 Airflow Scheduler는 모든 디렉토리 내부를 탐색하며 파일을 스캔


### 설정
  - '$AIRFLOW_HOME/airflow.cfg' 에 설정

```
dags_folder = ./dags
```

### ignore 설정
  - DAG Directory 내부에 Airflow Scheduler가 스캔하지 않고 무시해야할 파일 목록을 담는 파일
  - # $AIRFLOW_HOME/dags/.airflowignore

```
# $AIRFLOW_HOME/dags/.airflowignore

a.py
b/
```

# 2. operator
- Operator 에서 Dag 에서 이상적으로 단일 전제 작업을 정의
- idememt 란 동일한 입력을 통해 원하는 만큼 이 작업, 이 operator 를 실행할 수 있다는 뜻. 실행할 때 상관없이 같은 결과를 얻음.
- Dag 가 레시피 설명자와 같다면, Operator 는 레시피의 개별 설명서와 같음.

- task_id=<작업을 구분할 아이디> 을 가져야 한다.
- 그 외 params은 각 docs 확인


https://registry.astronomer.io/providers

## Operator type
## Basic
### ActionOperator 
- 간단한 연산 수행 operator

### TransferOperator 
- 데이터를 옮기는 operator

### sensor
- task 를 언제 실행시킬 triger event 를 기다리는 특별한 타입의 operator

### PythonOperator
- 파이썬 코드를 돌리는 작업
 
### BashOperator 
- bash 명령어를 실행시키는 작업

### SimpleHttpOperator 
- HTTP 요청(request)을 보내고 응답(response) 텍스트를 받는 작업
  
### HttpSensor
- 응답(response)하는지 확인할 때 사용하는 센서 기계

```
from airflow.providers.sqlite.operators.sqlite import SqliteOperator
from airflow.providers.http.sensors.http import HttpSensor
from airflow.providers.http.operators.http import SimpleHttpOperator
from airflow.operators.python import PythonOperator
from airflow.operators.bash import BashOperator
from airflow.operators.email import EmailOperator
```

## DATA
### SqliteOperator 
- SQL DB 사용과 관련된 작업
  
### OracleOperator
- airflow.providers.oracle.operators.oracle
- https://airflow.apache.org/docs/apache-airflow-providers-oracle/stable/_api/airflow/providers/oracle/operators/oracle/index.html
- https://mentha2.tistory.com/217

### ElasticsearchOperator
- apache-airflow-providers-elasticsearch
- https://airflow.apache.org/docs/apache-airflow-providers-oracle/stable/_api/airflow/providers/oracle/operators/oracle/index.html


# 3. Scheduler
- 다양한 DAG Run과 Task들을 스케쥴링 및 오케스트레이션한다.
- 또한 하나의 DAG Run이 전체 시스템을 압도하지 않도록 각 DAG Run의 실행 횟수를 제한하기도 한다.
- Meta Database에 DAG 정보 및 DAG Run에 대해 저장합니다.

# 4.Executor
- Scheduler 내부의 구성 요소
- Scheduler가 작업을 조정하는 동안 Executor는 실제로 작업을 실행한다.
- Sequential, Local, Celery, Kubernetes 등 Executor에는 여러 종류가 있다. (기본 값은 Sequential Executor)

# 5. Task
- 운영자의 특정 인스턴스
- Dag가 실행될 때 실행되는 실제 작업 단위
  - 실제 그 특정 시간에 그 단계를 실행한 자체를 Task 라고 함.

# 6. Worker
- Executor에 의해 만들어지며 Task를 실제로 실행하는 프로세스이다.
- Executor의 종류에 따라 Worker는 쓰레드, 프로세스, 파드가 될 수 있다.

# 7. Workflow
워크플로는 Dag에 의해 정의되는 전체 프로세스입니다 모든 작업과 종속성을 포함해서요

전체 데이터 파이프라인을 나타내죠 목표를 달성하기 위해 모든 조각이 어떻게 잘 맞는지

# 8. Meta Database
- DAG, 해당 실행 및 사용자, 역할 및 연결과 같은 기타 Airflow 구성에 대한 메타데이터를 저장한다.


# 9. Webserver
- Airflow의 Web UI
- Meta Database로 부터 DAG 정보를 읽어와 DAG 정보 및 DAG Run의 상태를 확인하고 실행할 수 있다.


