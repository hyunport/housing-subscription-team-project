> **엔코아 AI 오케스트레이션 1기 · 1차 팀 프로젝트** (2026.08.06 ~ 08.12 · 5인)
> 원본 팀 저장소: [kiwi248/aio-01-p1-team1](https://github.com/kiwi248/aio-01-p1-team1) · 학교 제출본: [encore-ai-campus/aio-01-p1-team1](https://github.com/encore-ai-campus/aio-01-p1-team1)
> 커밋 기록은 원본 그대로 옮겼고, 팀원 이메일은 GitHub 숨김 주소로 바꿨습니다.
>
> **내 역할**: AI 채팅 상담(Redis 기반 대화 이력 저장, Gemini 연동, 상담 요약 저장/조회, `chat_router`), AI 안내원(질문 의도 분류·답할 수 없는 질문 거절)

# 공공임대 및 분양 청약 통합 안내 서비스

여러 기관에 흩어져 있는 공공임대·분양 청약 정보를 한곳에 모아 조회하고, 관심 공고 즐겨찾기·주변 생활권 분석·AI 상담까지 받을 수 있는 통합 안내 서비스입니다. 관리자는 청약 공고를 등록·관리하고 실시간 로그 대시보드로 운영 상태를 모니터링합니다.

## 주요 기능

- **일반 사용자 (`FE_User/`)**: 청약 공고 조건검색·정렬, 즐겨찾기 관리, 주변 생활권(지하철·마트·병원) 지도 분석, AI 상담 챗봇·AI 안내원
- **관리자 (`FE_Admin/`)**: 청약 공고 CRUD(PDF·HWPX 공고문 AI 자동 추출 포함), 즐겨찾기 통계 조회, 실시간 요청 로그 대시보드 및 이력 조회

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Backend | Python, FastAPI, Pydantic, Uvicorn |
| Frontend | Streamlit, httpx |
| DB / Auth / Cache | Supabase (PostgreSQL, Auth), Upstash Redis |
| AI / Map | Google Gemini (`google-genai`), Kakao 지도 API, pydeck |
| 배포 (제출 당시) | Render (BE), Streamlit Community Cloud (`FE_User`, `FE_Admin`) |

## 폴더 구성

- [`BE/`](BE/) — FastAPI 백엔드 API, SQL 스키마, 테스트
- [`FE_User/`](FE_User/) — 일반 사용자 Streamlit 화면
- [`FE_Admin/`](FE_Admin/) — 관리자 Streamlit 화면
- [`docs/`](docs/) — 기획서, API 설계, DB 설계, 화면 설계 문서

상세한 아키텍처와 시연 순서는 [학교 제출본 README](https://github.com/encore-ai-campus/aio-01-p1-team1)에서 확인할 수 있습니다.
