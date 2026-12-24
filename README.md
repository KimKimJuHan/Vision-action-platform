# Vision Action Platform: 동작 인식 웹 서비스

영상을 올리거나 휴대폰 카메라를 연결하면, 사람별로 어떤 동작을 했는지 판별해 보여 주는 웹 서비스입니다.

| | |
|---|---|
| 기간 | 2026.11, 교육과정(교과 10) 최종 프로젝트 |
| 진행 | 개인 저장소에서 만든 코드로 시작해 5인 팀 작업으로 이어졌습니다 |
| 팀에서 맡은 부분 | 영상 읽기, 관절 추출, 특징 계산, 동작 판별로 이어지는 추론 파이프라인 |
| 문서 | [상세 문서](docs/DETAILS.md) (설계, DB, 모델, 테스트 결과) |

![분석 화면](docs/images/06_screen.png)

## 구성

```mermaid
flowchart LR
    B["브라우저"] --> D["Django<br/>웹 · API"]
    D --> P[("PostgreSQL")]
    D -- "작업 등록" --> R[("Redis")]
    R --> C["Celery Worker"]
    C -- "영상 전송" --> F["FastAPI<br/>관절 추출 · 동작 판별"]
    F -- "사람별 결과" --> C
    C -- "결과 저장" --> P
```

- Docker Compose로 서비스 5개를 실행합니다. 다른 기기에서 접속할 수 있는 포트는 Django 하나이고, FastAPI는 실행한 PC에서만 열립니다.
- 분석에 시간이 걸려 요청을 받으면 작업 번호를 먼저 돌려주고, Celery가 뒤에서 처리합니다. 화면은 1.5초마다 상태를 확인합니다.
- FastAPI는 영상을 받아 결과만 돌려주고, DB 저장은 Celery Worker가 맡습니다.

## 해결한 문제

| 증상 | 원인 | 조치 |
|---|---|---|
| AI 서버가 모델을 준비하지 못함 | 가벼운 Python 이미지에 MediaPipe용 그래픽 라이브러리가 없음 | Dockerfile에 라이브러리를 넣고, 빌드할 때 불러와 보는 검사 추가 |
| 컨테이너가 시작되지 않음 | 다른 프로젝트가 같은 포트를 사용 중 | 공개 포트를 `.env`에서 바꿀 수 있게 분리 |
| DB 재시작 직후 첫 요청이 500 오류 | 이미 끊긴 DB 연결을 다시 사용 | `CONN_HEALTH_CHECKS`로 재사용 전에 연결 확인 |
| 모든 예측이 "판단 불확실" | 기존 모델의 학습 샘플이 6개뿐이라 신뢰도가 0.21~0.32에 머묾 | 같은 규격으로 학습 샘플을 늘린 모델 사용 |

확인 과정은 [해결한 오류 사례](docs/DETAILS.md#해결한-오류-사례)와 [모델 설명](docs/DETAILS.md#6-사용한-모델과-입력-형식)에 있습니다.

## 실행

모델 파일은 용량이 커서 저장소에 없습니다. 먼저 [모델 준비](docs/DETAILS.md#2-1-모델기존-코드-준비-재학습-없음)를 따라 넣어 주세요.

```bash
cp .env.example .env            # DJANGO_SECRET_KEY, POSTGRES_PASSWORD 입력
docker compose up --build -d
docker compose exec django python manage.py createsuperuser
```

분석 화면은 http://localhost:8000/analyses/ 입니다.

테스트는 Django 28개, FastAPI 19개입니다.

```bash
docker compose exec django python manage.py test
cd ai_service && pip install pytest httpx scikit-learn && python -m pytest tests
```

## 폴더 구조

```text
├── backend/        Django 웹·API, Celery 작업
├── ai_service/     FastAPI 추론 서버, 학습 스크립트, 테스트
├── scripts/        모델 가져오기·교체
├── docs/           상세 문서, 화면 캡처
└── compose.yaml
```
