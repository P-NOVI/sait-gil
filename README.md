# 사잇길

> 복잡한 길에서, 당신만의 길을 찾다

축제·역 출구처럼 인파가 몰리는 곳에서 시각장애인이 사람 사이를 안전하게 걷도록 돕는 음성 보행 안내 앱이다. PWA로 만들고 Capacitor로 묶어 Android 앱으로 배포한다.

> 보행 보조 수단이다. 흰 지팡이·안내견·본인의 주변 확인을 대신하지 않는다.

## 해결하는 문제

인파 속에서는 앞을 알 수 없다. 얼마나 붐비는지, 어디서 위험이 오는지 미리 알기 어렵고, 기존 지도 앱의 보행 경로에는 혼잡과 경사가 반영되지 않는다. 두 단계로 해결한다.

| 단계 | 내용 |
| --- | --- |
| 출발 전 | 추천·덜 붐비는·완만한 세 경로를 음성과 화면으로 알리고 하나를 고르게 한다 |
| 걷는 중 | 휴대폰 카메라가 사람·차·신호등을 인식하고, 위험한 것만 골라 음성으로 알린다 |

## 주요 기능

- **음성 길안내**: 목적지를 말로 검색하고, 경로를 고르고, 회전·횡단보도 안내를 음성으로 듣는다. "집으로 갈게"처럼 말하면 경로 선택 없이 추천 경로로 바로 안내한다.
- **혼잡·경사를 반영한 경로**: Tmap 보행자 경로를 후보로 받아 혼잡 점수와 경사 점수를 따로 매겨 세 경로로 고른다.
- **미리 알림**: 경로 위 회전·횡단보도·계단과 혼잡 구간 시작 지점을 알림 거리 안에서 한 번씩 알린다.
- **온디바이스 비전**: YOLO26n(int8, 3.0MB)을 CameraX·LiteRT로 기기 안에서 돌린다. 카메라 영상은 기기 밖으로 보내지 않는다.
- **알림 중재**: 위험 > 경로 > 혼잡 순으로 우선순위를 두고, 더 높은 단계만 말을 끊는다.
- **접근성 설정**: 글자 크기, 음성 속도, 진동 세기, 인파 알림 민감도. 안내 방식만 바꾸고 경로에는 영향을 주지 않는다.

## 경로 결정 방식

자체 도로망 그래프로 경로를 계산하지 않는다. Tmap 보행자 경로를 후보로 받아 세 가지를 띄운다.

| 순서 | 경로 | 고르는 기준 |
| --- | --- | --- |
| 1 | 추천 경로 | Tmap 기본 옵션 그대로 받은 경로 (최단 위주) |
| 2 | 덜 붐비는 길 | 후보 중 S-DoT 혼잡 점수가 가장 낮은 경로 |
| 3 | 완만한 길 | 후보 중 DEM 경사 점수가 가장 낮은 경로 |

1. 추천 경로와, 검색 옵션·경유지를 바꾼 후보 경로를 Tmap에서 받는다.
2. 경로 선 위에 일정 간격으로 점을 찍는다.
3. 점마다 DEM 고도로 경사를, 주변 S-DoT 센서로 혼잡도를 구한다. 혼잡도는 지금 출발해 그 점에 닿는 시각(걸은 거리 ÷ 보행 속도)의 값을 쓴다.
4. 혼잡 점수와 경사 점수는 합치지 않고 따로 계산해 가장 낮은 경로를 고른다.

센서가 없는 곳은 서울 실시간 도시데이터(주요 121곳의 혼잡 단계)로 채우고, 점마다 둘 중 큰 값을 쓴다. 뒤 시간대는 LightGBM 유동인구 예측을 쓴다. 점 간격·센서 반경·후보 수는 설정으로 둔다.

## 구조

| 폴더 | 내용 |
| --- | --- |
| `frontend/` | React 19 · Vite · TypeScript PWA (화면, 음성·길안내, 알림 중재) |
| `frontend/src/platform/` | 음성·진동·화면 유지 등 기기 기능 (웹은 Web API, 앱은 Capacitor 플러그인) |
| `frontend/android/` | Capacitor Android 프로젝트. 비전은 Kotlin 플러그인(CameraX · LiteRT) |
| `backend/` | FastAPI · Python 3.12 (Tmap 프록시, 혼잡도, 경로 점수) |
| `backend/core/` | 외부 API·DB 없는 순수 계산 (점 찍기, 경사, 혼잡 매칭, 경로 고르기) |
| `ml/` | YOLO26n 변환, 거리 보정, 유동인구 예측 |
| `pipeline/` | DEM, S-DoT 센서 위치, 학습 데이터 전처리 |
| `.github/` | 이슈·PR 템플릿, 수집·예측 배치 워크플로 |

배포는 Render(백엔드·웹)와 Neon(PostgreSQL·Object Storage)이고, GitHub Actions가 서울 도시데이터·S-DoT·기상청을 수집하고 매일 예측을 돌린다.

## 기술 스택

- 프론트: React 19, TypeScript, Vite, Capacitor
- 앱 비전: Kotlin, CameraX, LiteRT, YOLO26n
- 백엔드: Python 3.12, FastAPI, uv
- 데이터·ML: LightGBM, PostgreSQL(Neon), GitHub Actions
- 외부 API: Tmap, 서울시 S-DoT·실시간 도시데이터, 기상청

## 실행

각 폴더의 `.env.example`을 복사해 `.env`를 만든다.

```bash
# 백엔드
cd backend
uv sync
uv run fastapi dev app/main.py

# 프론트엔드
cd frontend
npm install
npm run dev

# Android 앱 (Android Studio 필요)
cd frontend
npm run cap:sync
npm run cap:android
```

- Android는 `frontend/.env.android`에 배포된 HTTPS API 주소가 필요하다. 자세한 내용은 [`frontend/ANDROID.md`](frontend/ANDROID.md)를 본다.
- 수집 DB는 저장소 루트에서 `docker compose up -d`로 띄우고, `backend/`에서 `uv run python -m app.migrate collector`로 테이블을 만든다.
- 검사: 백엔드 `uv run ruff check . && uv run pytest`, 프론트 `npm run lint && npm test`.

## 한계

- 실사용자 접근성 평가는 아직 하지 않았다.
- 사람 거리 보정값은 한 사람·한 기종(Galaxy S21)의 사진으로 구했다. 다른 기종에서는 오차가 더 클 수 있다.
- 혼잡 예측과 경로 효과는 정량 평가를 하지 않았다.

## 팀

N.O.V.I

| 이름 | 담당 |
| --- | --- |
| 김정민 | 혼잡 데이터·수집 DB, 도착 시각 혼잡도, YOLO 학습 데이터·모델, 음성 안내·즐겨찾기, GPS 튐·거리 보정 |
| 김찬화 | 경로·길안내, 혼잡·경사 회피 경로, 온디바이스 비전, 알림 우선순위 중재 |
| 김희진 | 화면·안정성, 비전 플러그인 뼈대, 목적지 도착 판정, 카메라 판단 불가 안내 |

## 라이선스·출처

[MIT](LICENSE)

지도·도로 데이터 일부는 OpenStreetMap 기반이다. © OpenStreetMap contributors
