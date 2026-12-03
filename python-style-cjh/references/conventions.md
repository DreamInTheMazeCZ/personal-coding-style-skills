# 코딩 컨벤션 상세

`SKILL.md`의 핵심 규칙을 보강한다. 예시는 전부 실제 코드베이스에서 가져왔다.

## 목차

1. [명명 규칙](#1-명명-규칙)
2. [독스트링](#2-독스트링)
3. [주석](#3-주석)
4. [로깅](#4-로깅)
5. [타입힌트와 시그니처](#5-타입힌트와-시그니처)
6. [에러 처리](#6-에러-처리)
7. [문자열과 따옴표](#7-문자열과-따옴표)
8. [PEP 8과 공백](#8-pep-8과-공백)
9. [시큐어 코딩](#9-시큐어-코딩)

---

## 1. 명명 규칙

기본은 PEP 8이다: 함수·변수 `snake_case`, 클래스 `PascalCase`, 모듈 상수 `UPPER_SNAKE_CASE`.

그 위에 이 코드베이스만의 접두·접미 관행이 있다. 이름만 보고 무슨 동작인지, 어느 계층인지 알 수 있게 하려는 것이다.

### 함수 접두사

JavaScript의 `getUser()` / `postOrder()` 관례처럼 **접두사가 곧 동작**이다.

| 접두사 | 역할 | 위치 | 예시 |
| --- | --- | --- | --- |
| `get_` | 외부 API **GET** 호출 | `service/` | `get_mean_price`, `get_weather_forecast` |
| `post_` | 외부 API **POST** 호출 | `service/` | `post_ml_predict`, `post_slack_message` |
| `put_` / `patch_` | 외부 API PUT/PATCH 호출 | `service/` | `patch_order_status` |
| `select_` | DB 조회 | `db/` | `select_recent_view_count` |
| `insert_` | DB 삽입 | `db/` | `insert_ai_trade_price` |
| `update_` | DB 수정 | `db/` | `update_extraction_status` |
| `delete_` | DB 삭제 | `db/` | `delete_expired_session` |
| `calc_` | 값 산출·계산 | `<domain>/` | `calc_standard_price_fee` |
| `make_` | 응답·구조체 조립 | `model/` | `make_rent_response` |
| `validate_` | 입력·SQL 식별자 검사 | 쓰는 계층 | `validate_columns` |

- `get_`은 getter가 아니라 **HTTP GET 호출**이다. DB에서 꺼내는 것은 `select_`, 계산해서 얻는 것은 `calc_`.
- HTTP DELETE 호출은 DB `delete_`와 이름이 겹친다. `service/` 모듈에 두어 위치로 구분한다.
- 기존 `pred_price`처럼 이 규칙 이전의 이름은 그 파일을 고칠 때 따라가고, 신규는 위 표를 쓴다.

표에 없는 동작이면 **같은 문법으로 새로 만든다**: `<동사>_<대상>` (`record_trade_view`, `count_recent_trade_view`). 억지로 기존 접두사에 끼워 맞추지 않는다.

### 변수 접미사

딕셔너리 형태의 데이터 뭉치에는 `_data`를, 외부로 보낼 요청 본문에는 `_form`이나 `_input`을 붙인다.

```python
sub_data          # 수신 페이로드
insert_data       # DB에 넣을 딕셔너리
result_data       # 병합 완료된 결과
db_data           # DB에서 꺼낸 것
requests_data     # 라우터가 받은 pydantic 객체
pred_input_form   # 외부 API 요청 본문
```

### 클래스 내부 비공개

이름 맹글링을 쓰는 이중 밑줄 `__`를 쓴다 (`_` 한 개가 아니다).

```python
class PostgreSQL:
    def __init__(self):
        self.__conn_info = {...}

    def __connect_postgresql(self):
        ...

    def __close_db(self):
        ...
```

### 모듈 싱글턴

인스턴스를 만들어 쓰는 클래스는 **파일 맨 아래에서 한 번 생성**하고, 다른 모듈은 그 인스턴스를 임포트한다.

```python
# db/database.py 맨 아래
pg = PostgreSQL()
```

```python
# 사용하는 쪽
from db.database import pg
```

### 축약

`model_nm`처럼 축약을 쓰는 곳이 있으나 신규 코드에서는 **풀네임(`model_name`)을 기본**으로 한다. 다만 기존 파일을 고칠 때는 그 파일의 이름을 따라간다 — 한 파일 안에서 두 표기가 섞이는 것이 더 나쁘다.

---

## 2. 독스트링

`'''` 세 개의 작은따옴표. 열고 닫는 줄에는 내용을 쓰지 않는다.

```python
def insert_ai_trade_price(insert_data):
    '''
    직거래 수신 데이터
    ai_trade_price_analysis_dev 테이블 데이터 삽입
    '''
```

### 형식 — Google 스타일, 설명은 한글

서비스·API·DB 함수도 **입출력을 레이블로 명시한다.** 일반적인 Google 스타일 docstring과 같은 모양이라 IDE·문서 도구가 그대로 읽는다. 레이블은 영문, 설명은 한글.

```python
def post_ml_predict(model_name:str, inputs:dict[str, Any]) -> int:
    '''
    ML 시세예측 API 호출

    Args:
        model_name (str): 형식명
        inputs (dict[str, Any]): 예측 입력값 (manufacture_year, driving_time 필요)

    Returns:
        int: 예측 중고가 (원)

    Raises:
        httpx.HTTPStatusError: 예측 API가 4xx/5xx 응답한 경우
    '''
```

- 순서: 요약 한 줄 → 빈 줄 → `Args:` → `Returns:` → `Raises:` (해당 없는 섹션은 뺀다)
- 항목: `이름 (타입): 설명`. 타입은 시그니처와 같게 쓴다 — 시그니처를 고치면 독스트링도 고친다.
- `Raises:`는 **호출자가 잡아야 하는 예외만** 적는다. 내부에서 삼키고 기본값을 반환하면 `Returns:`에 실패 시 값을 적는다.
- 인자·반환이 없는 짧은 내부 헬퍼(`__close_db` 등)만 한 줄로 끝낸다.

ML·데이터 처리 코드는 `Parameter` / `Output` / `Return` 평문 레이블을 쓴다 (`references/data.md` 6절).

### 무엇을 적나

함수가 **무슨 일을 하는 물건인지** 명사형으로 적는 것이 지배적이다.

```python
'''
기준가액 기반 임대료 산출 함수
'''
```

```python
'''
파라미터 바인딩 INSERT, UPDATE 수행 메서드
'''
```

동작 설명이 필요하면 `~한다` 평서형으로 잇는다.

```python
'''
앱 시작 시 NATS 연결 및 구독을 자동 시작하고,
종료 시 정리한다. (단일 프로세스 상시 구동)
'''
```

### 놓치면 안 되는 전제

호출자가 모르면 사고나는 제약은 빈 줄 뒤 `*`로 단다.

```python
'''
직거래 수신 데이터 시세예측 후
ml_trade_price_analysis 테이블 데이터 삽입

* ml_trade_price_analysis 테이블은 형식명 + 제조연도 + 주행시간 기본키 설정으로 중복 인서트 방지
'''
```

### API 엔드포인트

라우터 함수의 독스트링은 FastAPI 자동 문서에 그대로 노출된다. 모드·분기가 있으면 요약 아래에 나열한 뒤 섹션을 붙인다. **테이블명 같은 내부 구현은 외부에 노출되므로 적지 않는다.**

```python
'''
임대료 산출 API

mode 0 : 기준가액 기반 산출
mode 1 : ML 모델 예측가 기반 산출 (default)
mode 2 : 통합 반환 모드

Args:
    requests_data (RequestCalculator): 형식명, 가산율, 호출 모드

Returns:
    dict: mode 0/1은 RentResponse, mode 2는 두 결과를 묶은 딕셔너리
'''
```

---

## 3. 주석

전부 한글. 코드가 *무엇인지*를 되풀이하지 않고 **무슨 단계인지, 왜 그런지**를 적는다.

### 블록 선행 주석

다음에 오는 몇 줄이 하나의 단계임을 표시한다. 가장 흔한 형태다.

```python
        # 값 스케일링
        std_price = std_price * 1000

        # 이진 탐색
        idx = bisect_right(RENT_THRESHOLDS, std_price) - 1
        fee = RENT_FEES[idx]
```

```python
        # 0년 중고가 가정
        inputs = {...}

        # 가산율 적용
        pred_price = pred_price * (1 + (additional_ratio / 100))
```

### 구분선

한 함수 안에서 처리 국면이 굵게 갈릴 때만 쓴다. 남발하면 의미가 죽는다.

```python
        # ===== ===== ===== 수신 데이터 DB 적재 ===== ===== =====
        ...
        # ===== ===== ===== 수신 데이터 시세예측 및 DB 적재 ===== ===== =====
```

### 후행 주석

필드의 의미, 값의 범위, 단위를 붙인다.

```python
    model_name:str   # 형식명
    allow_origins=["*"],           # 운영 가동 시 특정 도메인만 적용
    allow_methods=["POST", "GET"], # 해당 메서드만 처리
```

### 값이 왜 그 값인지

숫자가 비즈니스 규칙에서 나온 것이면 반드시 적는다. 나중에 바꿀 사람이 근거를 찾을 수 있어야 한다.

```python
        # 사용연수 변환 및 20년 초과 사용 처리
        used_year = datetime.now().year - manufacture_year if manufacture_year > 1900 else manufacture_year
        used_year = used_year if used_year < 20 else 20 # 데이터베이스에는 manufacture_year로 기록
```

### 미래 작업

지금 안 하는 것은 주석으로 남긴다.

```python
        # 추후에 추가
        # working_machine = sub_data.get('working_machine')
```

### 흐름 표시

`yield`처럼 제어가 넘어가는 지점은 눈에 띄게 표시하기도 한다.

```python
    yield  # ── 앱이 요청을 받는 동안 구독 유지 ──
```

---

## 4. 로깅

채널이 둘이다.

| 채널 | 용도 | 근거 |
| --- | --- | --- |
| `print()` | 흐름 추적, 수명주기 이벤트, 즉시 볼 이상 | 도커 컨테이너 배포 전제. `PYTHONUNBUFFERED=1`로 stdout이 곧 `docker logs` |
| `@apply_logger(logger_name, log_file_suffix)` | 함수 실패 시 트레이스백을 파일로 | 컨테이너 재시작에도 남는 이력. 로그 디렉터리는 볼륨으로 마운트 |

### 형식

```
[레벨] 한글 설명 - 값
[레벨] 한글 설명 : 값
```

레벨 태그는 대괄호 대문자 영문, 설명은 한글. 값을 덧붙일 땐 ` - ` 또는 ` : `로 잇고, 값이 없으면 설명만 쓴다.

### 레벨 선택

| 레벨 | 쓰는 때 | 예시 |
| --- | --- | --- |
| `[DEBUG]` | 정상 흐름의 추적점. 메시지 수신, 인서트 완료 | `print(f"[DEBUG] 수신 데이터 {subject} : {data}")` |
| `[INFO]` | 프로세스 수명주기 사건. 시작, 구독 개시, 종료 | `print("[INFO] 구독 시작 — 상시 구동")` |
| `[WARN]` | 자동 복구되는 이상. 재접속 시도 중 | `print("[WARN] NATS 연결 끊김 — 재접속 시도 중")` |
| `[ERROR]` | 실패. 예외 포착 지점 | `print(f"[ERROR] ML 예측 실패 - {e}")` |

### 예외를 찍을 때

타입까지 필요하면 `type(e).__name__`을 함께 낸다.

```python
            print(f"[ERROR] {type(e).__name__}: {e}")
```

### 파일 로깅 데코레이터

함수마다 `try/except` + 로거 호출을 반복하지 않으려고 데코레이터 하나로 묶는다. 흐름은 이렇다.

1. 데코레이터가 이름으로 로거를 직접 셋업한다 (`setup_logger`, 핸들러 중복 방지)
2. 함수는 그대로 실행한다 — 정상 흐름 추적은 함수 안 `print`가 맡는다
3. 예외가 나면 트레이스백(`exc_info=True`)을 파일에 남기고 **그대로 다시 올린다**

`utils/logger.py` 한 파일에 둔다.

```python
from logging.handlers import TimedRotatingFileHandler
from typing import Callable, ParamSpec, TypeVar
from functools import wraps

from config import LOG_DIR

import logging, os, inspect

P = ParamSpec('P')
R = TypeVar('R')


def setup_logger(logger_name:str, log_file_suffix:str) -> logging.Logger:
    '''
    파일 로거 셋업 함수 (자정 단위 회전, 30일 보관)

    Args:
        logger_name (str): 로거 이름
        log_file_suffix (str): 로그 파일 이름 ({log_file_suffix}.log)

    Returns:
        logging.Logger: 파일 핸들러가 붙은 로거
    '''
    logger = logging.getLogger(logger_name)
    logger.setLevel(logging.DEBUG)

    # 핸들러 중복 방지 (같은 이름으로 여러 번 셋업될 때)
    if logger.handlers:
        return logger

    os.makedirs(LOG_DIR, exist_ok=True)

    # 파일명에 날짜를 넣지 않는다 — 회전 시 핸들러가 날짜 접미사를 붙인다
    file_handler = TimedRotatingFileHandler(
        os.path.join(LOG_DIR, f'{log_file_suffix}.log'),
        when='midnight',
        backupCount=30,
        encoding='utf-8',  # 한글 깨짐 방지
    )
    file_handler.setFormatter(logging.Formatter('%(asctime)s - %(name)s - [%(levelname)s] - %(message)s'))

    logger.addHandler(file_handler)
    logger.propagate = False  # 루트 로거 경유 중복 출력 방지

    return logger


def apply_logger(logger_name:str, log_file_suffix:str = 'app') -> Callable[[Callable[P, R]], Callable[P, R]]:
    '''
    예외 발생 시 트레이스백을 파일에 기록하는 데코레이터

    * 인자·반환값은 기록하지 않는다 (비밀번호·토큰·개인정보 유출 방지)
    * 예외는 기록 후 그대로 다시 올린다 (삼키지 않음)

    Args:
        logger_name (str): 로거 이름
        log_file_suffix (str): 로그 파일 이름

    Returns:
        Callable: 동기·비동기 함수 모두에 쓰는 데코레이터
    '''
    target_logger = setup_logger(logger_name, log_file_suffix)

    def log_decorator(func:Callable[P, R]) -> Callable[P, R]:
        # 비동기 함수 — await까지 감싸야 예외를 잡는다
        if inspect.iscoroutinefunction(func):
            @wraps(func)
            async def async_wrapper(*args:P.args, **kwargs:P.kwargs):
                try:
                    return await func(*args, **kwargs)
                except Exception as e:
                    target_logger.error(f'{func.__qualname__} 실패 - {type(e).__name__}: {e}', exc_info=True)
                    raise
            return async_wrapper  # type: ignore[return-value]

        # 동기 함수
        @wraps(func)
        def wrapper(*args:P.args, **kwargs:P.kwargs) -> R:
            try:
                return func(*args, **kwargs)
            except Exception as e:
                target_logger.error(f'{func.__qualname__} 실패 - {type(e).__name__}: {e}', exc_info=True)
                raise
        return wrapper

    return log_decorator
```

```python
# config.py
LOG_DIR = os.getenv('LOG_DIR', './logs')
```

사용하는 쪽은 데코레이터만 붙인다. 로거 이름은 모듈·기능명, 파일 이름은 프로세스 단위로 묶는다. FastAPI 라우터는 `@router.post(...)` **아래**(함수에 가까운 쪽)에 둔다.

```python
@router.post('/calc')
@apply_logger('rent_fee', 'api')
def calc_rent_fee(requests_data:RequestCalculator) -> dict:
    ...


@apply_logger('pdf_extract', 'batch')
def extract_pdf_contents(file_id:int) -> bool:
    ...
```

- 데코레이터는 **실패만** 기록한다. 정상 흐름 추적은 `print`가, 실패 이력은 파일이 맡는다.
- 메시지에 `{e}`가 들어가므로, 예외 메시지에 비밀값·개인정보를 담지 않는다 (9절).
- 트레이스백은 파일에만 남긴다. API 응답에 싣지 않는다.
- 원본에 있던 `fitz` 임포트, `warnings.filterwarnings('ignore')` 같은 프로젝트 전용 설정은 로거 모듈에 두지 않는다.
- 도커에서는 `LOG_DIR`을 볼륨으로 마운트해야 컨테이너 교체 후에도 파일이 남는다.

```yaml
    volumes:
      - ./logs:/app/src/logs
```

### 한글 문장부호

설명을 잇는 대시는 em dash(`—`)를 쓴다. 값 구분자 ` - `(hyphen)와 역할이 다르다.

```python
print("[INFO] 구독 시작 — 상시 구동")     # 설명 잇기
print(f"[ERROR] ML 예측 실패 - {e}")      # 값 붙이기
```

---

## 5. 타입힌트와 시그니처

### 콜론은 붙이고, 화살표는 띄운다

```python
def calc_standard_price_fee(model_nm:str) -> dict:
def calc_ml_predict_fee(model_nm:str, additional_ratio:int) -> dict:
def calc_rent_fee(requests_data:RequestCalculator) -> dict:
```

`model_nm: str`이 아니라 `model_nm:str`이다. 포매터(`black`, `ruff format`)를 돌리면 이게 전부 바뀌므로 **요청 없이 포매터를 도입하지 않는다.**

pydantic 모델 필드도 같다.

```python
class RequestCalculator(BaseModel):
    model_name:str
    additional_ratio:int = Field(default=0, ge=-100, le=100)
```

### 반환형

신규 함수에는 반드시 단다. 이 코드베이스는 응답 객체 대신 딕셔너리를 돌려주는 쪽을 택했다 — 대신 **모양이 고정된 딕셔너리는 `TypedDict`로 선언**해 맨 `dict`보다 강하게 건다. 런타임에는 그대로 dict라 기존 관행과 충돌하지 않는다.

```python
from typing import Literal, TypedDict


class RentResult(TypedDict):
    predict_price:int
    rent_fee:int
    source:Literal['standard_price', 'ml_predict']


class RentResponse(TypedDict):
    request:dict[str, str]
    response:RentResult
```

### typing 활용

타입은 할 수 있는 만큼 구체적으로 건다. 런타임 동작은 바뀌지 않지만 IDE가 오타·잘못된 키를 잡아준다.

| 상황 | 쓰는 것 | 예시 |
| --- | --- | --- |
| 컬렉션 | 내장 제네릭 (`typing.List` 아님) | `list[str]`, `dict[str, int]`, `tuple[int, ...]` |
| 없을 수 있음 | `X \| None` | `file_id:int \| None = None` |
| 정해진 값 몇 개 | `Literal` | `mode:Literal[0, 1, 2]`, `order:Literal['ASC', 'DESC']` |
| 고정 모양 딕셔너리 | `TypedDict` | 위 `RentResponse` |
| 바뀌면 안 되는 상수 | `Final` | `RENT_RATIO:Final[float] = 0.03` |
| 함수 인자·데코레이터 | `Callable`, `ParamSpec`, `TypeVar` | 4절 `apply_logger` |
| 정말 모르는 모양 | `Any` | 외부 API 원본 응답 정도로 한정 |

pydantic 필드도 같다. `Literal`로 거는 편이 `ge`/`le`보다 허용값이 바로 읽힌다.

```python
    mode:Literal[0, 1, 2] = 1   # 0 : 기준가액, 1 : ML (default), 2 : 통합
```

### 인자가 많을 때

세로로 펼치고 닫는 괄호를 한 단 들여쓴 자리에 둔다.

```python
def make_rent_response(
        model_name:str,
        predict_price:int,
        rent_fee:int,
        source:str
    ) -> dict:
```

---

## 6. 에러 처리

### 항상 `Exception as e`

맨 `except:`도, `BaseException`도 쓰지 않는다. 잡은 예외는 반드시 로그에 남긴다.

### 계층별 종결 방식

**인프라 계층** — 실패를 위로 올린다. 롤백하고, 찍고, `raise`.

```python
    def query_execute_params(self, query, params):
        conn = self.__connect_postgresql()
        cur = conn.cursor()
        try:
            cur.execute(query, params)
            self.conn.commit()
            return True
        except Exception as e:
            self.conn.rollback()
            print(f"[ERROR] {type(e).__name__}: {e}")
            raise
        finally:
            cur.close()
            self.__close_db()
```

`finally`에서 커서와 커넥션을 반드시 정리한다.

**도메인·응답 계층** — 형태가 같은 안전 기본값을 돌려준다. 호출자(대개 API 라우터)가 응답 구조를 신뢰할 수 있어야 하므로, 실패했다고 `None`이나 다른 모양을 주지 않는다.

```python
    except Exception as e:
        print(e)
        return make_rent_response(model_nm, 0, 0, 'standard_price')
```

값이 0인 것으로 실패를 표현하고, 키 구성은 성공 응답과 동일하게 유지한다.

### 성공 여부 검사 후 예외 발생

DB 헬퍼가 `True`/`False`를 돌려주면 호출부에서 판단해 올린다.

```python
    if pg.query_execute_params(query, insert_data):
        print(f"[DEBUG] DB 인서트 성공 - {insert_data}")
    else:
        raise Exception(f"[ERROR] 수신 데이터 DB 인서트 실패 - {insert_data}")
```

### 하지 말 것

```python
        except Exception as e:
            pass          # 실패를 소리 없이 삼킨다
```

`subscribe.py`에 이 형태가 남아 있지만 **알려진 부채**이며 주석(`인서트 실패 시 작동 중단`)과도 어긋난다. 새 코드에 복제하지 않는다.

---

## 7. 문자열과 따옴표

작은따옴표 `'...'`가 기본이다. 딕셔너리 키, 짧은 리터럴, 경로 모두.

```python
    inputs = {
        'model_name':model_nm,
        'manufacture_year':0,
        'category':'AC',
    }
```

**딕셔너리 콜론은 띄운다** (`'model_name': model_name`). 타입힌트 콜론을 붙이는 것과 반대이므로 헷갈리기 쉽다 — 타입은 붙이고, 값은 띄운다.

```python
    result_data = {
        'trade_idx': sub_data.get('trade_idx'),
        'product_price': sub_data.get('product_price'),
    }
```

붙여 쓴 리터럴이 일부 남아 있으나(`calculation.py`의 `inputs`) 소수다. 기존 파일을 고칠 때는 그 리터럴의 기존 간격을 따라가고, 새로 쓰는 딕셔너리는 띄운다.

### f-string

값 삽입은 전부 f-string. `%` 포매팅이나 `.format()`은 쓰지 않는다.

### SQL

여러 줄 `f'''...'''`로 쓰고 들여쓴다. 키워드는 대문자.

```python
    query = f'''
    SELECT model_name, machine_price
    FROM trained_result
    WHERE model_name = %s
    '''
```

**값은 절대 f-string으로 끼워 넣지 않는다.** 위치 바인딩은 `%s`, 이름 바인딩은 `%(col)s`를 쓰고 실제 값은 파라미터로 넘긴다.

컬럼명을 동적으로 조립할 때는 **화이트리스트 검사 후 `psycopg2.sql.Identifier`로 감싼다.** 페이로드 키가 곧 컬럼명이 되는 구조라, 검사 없이 f-string으로 붙이면 키 자체가 인젝션 경로가 된다. 형태는 `references/data.md` 2절.

### 조건부 치환

짧은 매핑은 삼항 연쇄로 한 줄에 쓴다.

```python
        category_name = 'AC' if category_name == '트랙터' else 'AD' if category_name == '이앙기' else 'AE'
```

---

## 8. PEP 8과 공백

**PEP 8을 기본으로 지킨다.** 의도적 예외는 둘뿐이다.

| 예외 | PEP 8 | 이 스타일 |
| --- | --- | --- |
| 타입힌트 콜론 (E231) | `model_name: str` | `model_name:str` |
| 압축 import (E401) | 한 줄에 하나 | `import asyncio, json` (맨 아래 한 줄) |

나머지는 PEP 8 그대로다.

- 들여쓰기 4칸, 탭 금지.
- 최상위 함수·클래스 사이 **2줄**, 클래스 메서드 사이 1줄.
- 줄 길이는 **99자 이내**. 넘으면 괄호 안에서 줄을 바꾼다 (`\` 줄 잇기 대신).
- 연산자·대입 `=` 앞뒤 공백. 키워드 인자 기본값은 붙이되(`when='midnight'`), 타입힌트가 붙은 기본값은 띄운다(`log_dir:str = LOG_DIR`).
- `None`·불리언 비교는 `is` / `is not` / 진릿값 (`== None`, `== True` 금지). 빈 컬렉션은 `if not items:`.
- 와일드카드 import(`from x import *`) 금지.
- 함수 본문 안에서 논리 단계마다 빈 줄로 끊고, 그 앞에 선행 주석을 단다.
- 딕셔너리 리터럴은 항목당 한 줄, 마지막 항목에도 쉼표를 남긴다.

포매터는 여전히 돌리지 않는다 — 두 예외를 전부 되돌리기 때문이다. 점검이 필요하면 `pycodestyle --ignore=E231,E401 --max-line-length=99`처럼 예외만 끄고 본다.

---

## 9. 시큐어 코딩

코드를 쓸 때마다 확인하는 목록이다.

### 비밀값

- 비밀번호·토큰·API 키는 `config.py`가 **환경변수에서만** 읽는다. 코드·노트북·주석·기본값에 하드코딩하지 않는다 (`os.getenv('DB_PW', 'password')` 금지).
- `.env`는 `.gitignore`·`.dockerignore` 둘 다에 넣는다. Dockerfile에 `ENV DB_PW=...`로 굽지 않는다.
- 비밀값과 개인정보(이름·전화번호·주민번호)는 `print`·파일 로그·예외 메시지·API 응답 어디에도 내보내지 않는다. 요청 본문 전체를 찍을 때도 해당 필드는 가린다.

### 입력 검증

- 외부에서 들어오는 값(요청 본문·쿼리 파라미터·메시지 페이로드)은 **pydantic 모델로 받아** 타입·범위·길이를 진입점에서 거른다. `Field(ge=, le=, max_length=)`, `Literal`.
- SQL에 들어가는 값은 바인딩, 식별자는 화이트리스트 (`references/data.md` 2절).
- 파일 경로를 입력으로 받으면 기준 디렉터리 밖으로 나가는지 검사한다.

```python
    # 경로 탈출 방지 (../ 등)
    target = os.path.realpath(os.path.join(UPLOAD_DIR, file_name))
    if not target.startswith(os.path.realpath(UPLOAD_DIR) + os.sep):
        raise ValueError(f'[ERROR] 허용되지 않은 경로 - {file_name}')
```

### 쓰지 않는 것

| 금지 | 대신 |
| --- | --- |
| `eval`, `exec` | 매핑 딕셔너리, `ast.literal_eval` |
| 신뢰 못 할 데이터의 `pickle.load` | JSON. 모델 파일은 직접 만든 것만 로드 |
| `yaml.load` | `yaml.safe_load` |
| `subprocess(..., shell=True)` | 인자 리스트 `subprocess.run(['cmd', arg])` |
| `random`으로 토큰 생성 | `secrets.token_urlsafe()` |
| `requests`/`httpx`에 `verify=False` | 인증서 검증 유지 |

### 외부 호출

- HTTP 호출에는 **항상 `timeout`을 준다** (`httpx.post(url, json=data, timeout=10)`). 없으면 상대가 멈췄을 때 워커가 같이 멈춘다.
- 응답은 `raise_for_status()` 후 쓰고, 받은 JSON도 필요한 키만 꺼내 검사한다.

### 응답과 설정

- API 에러 응답에 트레이스백·SQL·내부 경로를 싣지 않는다. 상세는 파일 로그에, 응답엔 한글 요약만.
- CORS `allow_origins=["*"]`는 개발용이다. 운영은 도메인을 명시한다 (기존 코드의 주석 `운영 가동 시 특정 도메인만 적용`이 그 뜻).
- Docker 이미지는 가능하면 비루트 사용자로 실행한다 (`USER app`).
