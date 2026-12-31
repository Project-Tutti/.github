<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Project-Tutti/.github/main/profile/assets/tutti-icon-dark.png">
  <img src="https://raw.githubusercontent.com/Project-Tutti/.github/main/profile/assets/tutti-icon-light.png" width="100" alt="Tutti 아이콘">
</picture>

# 🎼 Tutti

**내 곡에 어울리는 악기 파트를 만들어 주는 AI 생성 서비스**

MIDI로 곡을 올리고 악기를 고르면, AI가 그 곡에 어울리는 선택한 악기의 연주를 새로 생성해 악보로 보여줍니다.

## 왜 만들었나요?

밴드나 앙상블을 하다 보면 우리 악기 구성에 맞는 악보가 없을 때가 많습니다. 없는 파트를 직접 쓰기는 어렵고, 전문가에게 맡기자니 비용이 부담됩니다.

Tutti는 작곡을 배우지 않은 사람도 좋아하는 곡에 자기 악기를 더해 합주할 수 있게 하려고 시작했습니다.

## 이렇게 사용해요

1. **악기 선택과 업로드**: 추가할 악기를 고르고 MIDI 파일을 올립니다.
2. **조건 설정**: 트랙별 악기를 확인하고, 새 파트의 음역대와 장르를 정합니다.
3. **AI 생성**: 진행률을 실시간으로 확인합니다.
4. **감상과 다운로드**: 악보를 보며 듣고, MIDI · MusicXML · PDF로 받습니다.

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 악기 파트 생성 | 올린 곡의 트랙을 바탕으로, 선택한 악기의 파트를 어울리게 생성 |
| 음역대 · 장르 설정 | 연주할 수 있는 음역과 6개 장르 중에서 선택 |
| 악보 플레이어 | 악보를 보며 재생하고, 악기별로 음소거하거나 하나만 듣기 |
| 버전 관리 | 같은 곡을 다른 조건으로 다시 생성하고 보관함에서 관리 |

## 구조

```mermaid
flowchart LR
    U([사용자]) --> FE["Frontend<br/>Next.js"]
    FE -->|REST| API["API Server<br/>Spring Boot"]
    API -->|진행률 SSE| FE
    API --> DB[("PostgreSQL")]
    API -->|변환 요청| CV["Converter<br/>FastAPI + MuseScore"]
    API -->|작업 등록| R[("Redis Streams")]
    R -->|작업 수신| AI["AI Worker<br/>Qwen2.5-0.5B"]
    AI -->|결과 콜백| API
```

생성에는 몇 분이 걸리기 때문에 요청을 Redis Streams에 쌓고, GPU 서버의 AI Worker가 하나씩 처리합니다.

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Frontend | Next.js, React, TypeScript, Tailwind CSS, TanStack Query, Zustand, OpenSheetMusicDisplay |
| Backend | Java, Spring Boot, PostgreSQL, Redis |
| AI | PyTorch, Transformers, Qwen2.5-0.5B |
| Converter | FastAPI, MuseScore |
| Infra | GKE, Docker, GitHub Actions, Prometheus, Loki |

## 저장소

| 저장소 | 역할 |
| --- | --- |
| [tutti-frontend](https://github.com/Project-Tutti/tutti-frontend) | 웹 클라이언트 |
| [tutti-backend-api](https://github.com/Project-Tutti/tutti-backend-api) | 메인 API 서버 |
| [tutti-backend-ai](https://github.com/Project-Tutti/tutti-backend-ai) | AI 추론 서버 |
| [tutti-backend-midi-convert](https://github.com/Project-Tutti/tutti-backend-midi-convert) | MIDI · MusicXML · PDF 변환 서버 |
| [tutti-machine-learning](https://github.com/Project-Tutti/tutti-machine-learning) | 모델 학습과 실험 |

## 팀

| <img src="https://avatars.githubusercontent.com/u/89789115?v=4" width="90" alt="손기훈"> | <img src="https://avatars.githubusercontent.com/u/83367652?v=4" width="90" alt="eddy81848"> | <img src="https://avatars.githubusercontent.com/u/92271230?v=4" width="90" alt="sonicwarp"> |
| :---: | :---: | :---: |
| [손기훈](https://github.com/S-Gihun) | [eddy81848](https://github.com/eddy81848) | [sonicwarp](https://github.com/sonicwarp) |
| **Frontend** | **Backend** | **AI** |
