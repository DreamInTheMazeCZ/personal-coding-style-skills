# python-style-cjh

CJH의 Python 코딩·데이터 작업 스타일을 Claude Code에 가르치는 스킬.

Python 파일·주피터 노트북 작성, FastAPI·DB·pandas 작업, 커밋 메시지 작성 시 Claude가 자동으로 읽고 이 스타일대로 코드를 쓴다. 사용자가 "스타일"을 따로 말하지 않아도 Python·데이터 작업이면 적용된다.

## 설치

```bash
# 개인 스킬 (모든 프로젝트)
git clone https://github.com/DreamInTheMazeCZ/personal-coding-style-skills.git
cp -r personal-coding-style-skills/python-style-cjh ~/.claude/skills/
```

프로젝트 단위로 쓰려면 `<repo>/.claude/skills/python-style-cjh/`에 복사한다. 설치 후 Claude Code를 다시 시작하면 스킬 목록에 나타난다.

## 구성

```
python-style-cjh/
├── SKILL.md                  # 핵심 규칙 15개 — Claude가 먼저 읽는 문서
└── references/
    ├── conventions.md        # 명명·독스트링·주석·로깅·타입힌트·에러 처리·PEP 8·시큐어 코딩
    ├── structure.md          # 패키지 구조, config, FastAPI 계층, Docker·README·커밋 관리
    ├── data.md               # DB 접근, SQL 유효성 검사, pandas, 파일 입출력
    └── research.md           # 노트북·실험 코드, 연구노트 회차·데이터 파일 이름
```

`SKILL.md`만 항상 읽히고, `references/`는 작업 종류에 따라 필요할 때 읽힌다.

## 핵심 규칙 요약

| 영역 | 규칙 |
| --- | --- |
| 언어 | 독스트링·주석·로그·README·커밋 설명은 한글, 식별자·SQL·레벨 태그는 영문 |
| 독스트링 | `'''` 작은따옴표. 서비스·연구 코드는 Google 스타일 `Args:` / `Returns:` / `Raises:` (설명 한글), ML·데이터 코드는 `Parameter` / `Output` / `Return` |
| 로깅 | `print("[INFO] 한글 설명 - 값")` (도커 stdout) + 실패 트레이스백은 `@apply_logger` 파일 로깅 데코레이터 |
| 함수 접두사 | `get_`/`post_` 외부 API 호출, `select_`/`insert_`/`update_`/`delete_` DB, `calc_`/`make_`/`validate_` |
| 타입힌트 | `model_name:str` 콜론 무공백, `-> dict` 띄움. `TypedDict`·`Literal`·`Final`·`ParamSpec` 적극 활용 |
| PEP 8 | 기본 준수. 예외는 콜론 무공백(E231)과 압축 `import a, b`(E401) 둘뿐 |
| import | `from` 블록을 출처별로 묶고, 이름 없는 `import`는 맨 아래 한 줄 |
| SQL | 값은 `%s` / `%(col)s` 바인딩, 컬럼명은 화이트리스트 + `psycopg2.sql.Identifier` |
| 시큐어 코딩 | 비밀값은 환경변수로만, 로그 노출 금지, pydantic 입력 검증, `eval`·`shell=True`·`verify=False` 금지, HTTP `timeout` 필수 |
| pandas | 한 줄에 한 연산 + 한글 주석, `inplace=True`·체이닝·`df.col` 금지 |
| 설정 | 환경변수·비즈니스 상수 모두 `config.py`, 필수값은 시작 시점에 실패 |
| 커밋 | `Add:` / `Fix:` / `Mod:` / `Docs:` + 한글 한 줄 |

## 예시

```python
from typing import Any

from config import ML_API_URL
from utils.logger import apply_logger

import httpx


@apply_logger('ml_predict', 'api')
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
    # 예측 요청
    response = httpx.post(f'{ML_API_URL}/predict', json={'model_name': model_name, **inputs}, timeout=10)
    response.raise_for_status()

    print(f"[DEBUG] 예측 완료 - {model_name}")
    return int(response.json()['predict_price'])
```

## 의도적으로 하지 않는 것

포매터(`black`·`ruff format` — 콜론 간격과 압축 import를 되돌린다), 구조화 JSON 로그, ORM·커넥션 풀, 상대 임포트, 영문 주석, 선제적 추상화. 요청 없이 도입하지 않는다.
