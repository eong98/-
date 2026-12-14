<div align="center">

# 장우원 · Backend Developer

**Java · Spring Boot 백엔드** 와 **Python 기반 AI(LLM · Vision)** 를 함께 다루는 개발자

웹에이전시 3년 실무 위에, AI를 서비스의 기능으로 설계하는 백엔드로 확장하고 있습니다.

<br>

<img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/>
<img src="https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white"/>
<img src="https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/YOLOv5-00FFFF?style=flat-square&logo=yolo&logoColor=black"/>
<br>
<img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>
<img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white"/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>

<br><br>

| 💼 실무 | 🏗️ 신규 구축 | 🔧 운영 · 유지보수 | 👥 팀 프로젝트 | 🌳 운영 중 서비스 | 🏆 교육 과정 |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **3년** | **20여 건** | **150여 개사** | **PL(팀장)** | **유형숲** | **최우수상** |

📧 dndnjs6918@naver.com ・ 📍 서울 관악구

</div>

---

## 📑 목차

| | 섹션 | 한 줄 요약 |
|:---:|---|---|
| 🤖 | [AI 팀 프로젝트 — 알리미오](#allimio) | 무인매장 CCTV 실시간 AI 관제 · **PL** · 엣지 AI 단독 개발 |
| 🌳 | [운영 중인 서비스 — 유형숲](#foresttype) | 테스트 플랫폼 · **1인 기획부터 운영까지** · 서비스 중 |
| 🧗 | [개인 프로젝트 — CLIMB:ON](#climbon) | 암장 검색 · 커뮤니티 · 스토어 · AI · **1인 3-티어 개발** |
| 💼 | [실무 프로젝트](#work) | 쇼핑몰 · 교육 · 학회 · SOAP 연동 대표 6건 |
| 🔧 | [유지보수 담당 사이트](#maintenance) | 150여 개사 / 300여 개 도메인 |
| 🛠️ | [기술 스택](#stack) · [교육 · 수상 · 자격증](#edu) | |

> [!NOTE]
> 실무 프로젝트는 **고객사 자산이라 소스를 공개할 수 없어**, 담당 업무와 설계 의도 중심으로 정리했습니다.
> 유형숲은 운영 중인 서비스라 저장소를 비공개로 두고 있으며, 팀 프로젝트와 CLIMB:ON은 저장소 링크에서 코드를 확인할 수 있습니다.

---

<a id="allimio"></a>

## 🤖 AI 팀 프로젝트 — 알리미오(allimio)
### 무인매장 CCTV 실시간 AI 관제 시스템

> **역할 : PL(팀장) · 아키텍처 및 DB 설계 총괄 · 매장/CCTV 관제 도메인 · 엣지 AI 단독 개발**
> 4인 팀 · 2026.07 ~ 2026.10

무인 매장의 CCTV 영상을 AI가 실시간 분석해 **폭행 · 기물파손 · 쓰러짐(응급) · 무단침입 · 장시간체류 · 화재**
6종의 이상 상황을 감지하고, 관리자에게 즉시 알리는 관제 서비스입니다.

| 저장소 | 구성 | 참여 |
|---|---|:---:|
| [team2_react_v1](https://github.com/eong98/team2_react_v1) | 프론트엔드 (React 19 · TypeScript · Vite · Zustand) | 4명 |
| [team2_jpa_v1](https://github.com/eong98/team2_jpa_v1) | 비즈니스 백엔드 (Spring Boot · JPA · Oracle · JWT · Redis) | 4명 |
| [team2_fastapi_v1](https://github.com/eong98/team2_fastapi_v1) | AI 서버 (FastAPI · LangChain · LangGraph · ChromaDB) | 4명 |
| [team2_jetson](https://github.com/eong98/team2_jetson) | 엣지 디바이스 추론 (Jetson Nano · YOLOv5) | **단독 개발** |

#### ✨ 핵심 성과

| 무엇을 | 어떻게 | 결과 |
|---|---|---|
| **전송량 · GPU 부하** | 엣지에서 1차 확정, 애매한 프레임만 서버에서 재판정하는 2단계 구조 설계 | 전체 영상 전송 없이 이벤트 판정 |
| **엣지 실시간성** | 640 입력에서 추적이 끊기던 문제를 입력 크기 조정으로 개선 | **약 4fps → 약 8fps** |
| **팀 개발 효율** | 착수 전 전 도메인 통합 ERD · 테이블 정의서 확정 | 스키마 변경으로 인한 **재작업 0** |
| **배포** | GitHub Actions → GHCR → Kubernetes, 실패 시 자동 롤백 | `main` push만으로 배포 |

---

### 🎥 AI 파이프라인 — 엣지 + 서버 2단계 판단 구조

**해결할 문제** — 모든 CCTV 영상을 서버로 보내 분석하면 네트워크 비용과 GPU 부하가 매장 수에 비례해 증가합니다.
반대로 엣지 디바이스에서만 판단하면 Jetson Nano의 연산 성능상 정확도가 떨어집니다.
그래서 **판단 난이도에 따라 처리 위치를 나눴습니다.**

```mermaid
flowchart LR
    CAM["📷 CCTV"] -->|RTSP / USB| JET["Jetson Nano<br/>YOLOv5 + 직접 구현 추적기"]
    JET -->|"명확한 이벤트<br/>(침입 · 체류 · 입퇴장)"| SPRING["Spring Boot<br/>CCTV_ISSUE 저장"]
    JET -->|"애매한 이벤트<br/>(프레임 이미지만)"| AI["FastAPI + H200<br/>AI 재검토"]
    AI -->|최종 확정| SPRING
    SPRING -->|WebSocket| DASH["🖥️ 관제 대시보드<br/>(React)"]
```

| 단계 | 처리 위치 | 내용 |
|---|---|---|
| **① 탐지 · 추적** | Jetson Nano | YOLOv5로 사람을 탐지하고, **직접 구현한 추적기**로 `track_id` 를 부여해 입장 · 퇴장을 구분 |
| **② 1차 판단 (확정)** | Jetson Nano | 입장/퇴장(`CCTV_VISITOR`), 영업시간 외 무단침입, 장시간체류처럼 **규칙으로 확정 가능한 이벤트는 엣지에서 유형코드까지 확정**해 서버로 전송 |
| **③ 2차 판단 (재확인)** | H200 GPU 서버 | 쓰러짐 · 폭행 후보는 **해당 프레임 이미지만** 서버로 전송, AI가 실제 화면을 보고 최종 확정 → 오탐 저감 |
| **④ 저장 · 알림** | Spring Boot | 확정된 이벤트를 `CCTV_ISSUE` 에 저장하고 **WebSocket** 으로 관리자에게 실시간 알림 |

> [!TIP]
> 전체 영상을 서버로 보내지 않고 **"확정 가능한 건 엣지에서, 애매한 것만 이미지로 서버에"** 로 나눈 것이 이 설계의 핵심입니다.

<details>
<summary><b>🔍 왜 YOLOv5인가 · 왜 추적기를 직접 구현했나</b></summary>

<br>

**모델 선정 — 왜 YOLOv5 인가**

Jetson Nano는 연산 성능과 메모리가 제한적이라, 모델 크기가 곧 실시간 처리 가능 여부를 결정합니다.
상위 버전 대비 **YOLOv5(s 모델)가 더 가볍고 Jetson 환경에서의 레퍼런스와 배포 자료가 풍부**했으며,
이 프로젝트에서 필요한 것은 세밀한 분류가 아니라 **사람 탐지와 추적** 이었기 때문에
YOLOv5로도 목표 정확도를 충분히 확보할 수 있다고 판단해 채택했습니다.
정밀 판정이 필요한 쓰러짐 · 폭행은 어차피 서버 단 2차 판정으로 넘기는 구조이므로,
엣지 모델은 **가볍고 안정적으로 계속 도는 것**이 더 중요하다고 보았습니다.

**추적기를 직접 구현한 이유**

같은 이유로 추적기도 외부 라이브러리 대신 **IOU 매칭 + 속도 예측 + 짧은 미탐지 허용** 만 갖춘 가벼운 추적기를 직접 작성했습니다.
무인 매장은 동시에 화면에 잡히는 사람 수가 적어, 무거운 추적 알고리즘보다 Jetson에서 프레임을 놓치지 않는 쪽이 판정 정확도에 더 중요했습니다.

**입력 크기 조정으로 실시간성 확보**

640 입력에서는 약 4fps로 추적이 끊기는 문제가 있어, 입력 크기를 조정해 약 8fps까지 개선했습니다.

</details>

---

### 💬 매뉴얼 기반 RAG 챗봇 — 팀원과 공동 작업

> 챗봇 상담 도메인 담당 팀원이 구현을 주도했고, 코드를 함께 보며 작업해 전체 흐름을 이해했습니다.

```mermaid
flowchart LR
    DOC["📄 매뉴얼 파일"] -->|BGE-M3 임베딩| VDB[("벡터 저장소")]
    USER["👤 사용자"] <-->|WebSocket 실시간 대화| BOT["챗봇 (LLM)"]
    BOT -->|유사 문단 검색| VDB
    BOT -->|Tool Calling| MENU["메뉴 추천 → 해당 기능 연결"]
```

- **RAG** — 매뉴얼을 **BGE-M3** 임베딩 모델로 벡터화해 저장하고, 질문과 가까운 내용을 검색해 LLM 답변의 근거로 사용
- **자동 구성** — 매뉴얼만 등록하면 별도 개발 없이 챗봇이 구성
- **실시간 대화** — 사용자와의 대화를 **WebSocket** 으로 주고받도록 구성
- **Tool Calling** — 질문에 맞는 메뉴를 추천하고 해당 기능까지 이어지도록 자동화

---

### 👤 PL(팀장) — 설계 총괄 및 팀 리딩

<details>
<summary><b>펼쳐 보기 — 기획 · 아키텍처 · 통합 DB · 역할 분담</b></summary>

<br>

**1. 서비스 기획 및 주제 선정**
- 무인점포 절도 신고 건수 추이(2021년 3,514건 → 2025년 11,015건, 경찰청 집계), 한국소비자원 실태조사, 실제 사건 사례를 조사해 **문제 정의와 서비스 필요성을 근거 기반으로 정리**
- 세콤 · 에스원 등 기존 물리보안 서비스와 **기능 · 요금 구조를 비교 분석**하여, "기존 CCTV만으로 별도 장비 없이 상시 AI 판단" 이라는 서비스 차별점과 **CCTV 대수 구간별 구독제** 과금 모델을 설계

**2. 전체 아키텍처 설계**
- 서비스를 **프론트엔드 / 비즈니스 백엔드 / AI 백엔드 / 엣지 디바이스** 4계층으로 분리하고 계층 간 통신 방식(REST API · WebSocket)을 정의
- 비즈니스 로직(Spring Boot)과 AI 추론(FastAPI)을 **별도 서버로 분리** — AI 연산 부하가 서비스 응답에 영향을 주지 않도록 하고, 모델 교체 시 비즈니스 코드를 수정하지 않도록 구성
- 저장소를 계층별로 4개로 나누어, 팀원이 서로의 빌드에 영향을 주지 않고 병렬 개발할 수 있는 구조 확립

**3. 통합 DB 스키마 설계 (전 도메인 ERD 작성)**
- 팀원 각자가 테이블을 따로 만들면 개발 중간에 스키마가 충돌한다고 판단해, **개발 착수 전 전 도메인 테이블을 하나의 스키마로 통합 설계**
- `SHOP` · `MEMBER` · `CCTV` · `CCTV_ISSUE` · `CCTV_VISITOR` · `SHOP_ORDER` · `SHOP_PRODUCT` · `NOTIFICATION` 등 전체 테이블과 관계를 ERD로 확정한 뒤 개발 시작
- **메뉴–페이지–DB 매핑표**와 **테이블 정의서**를 문서로 작성해 팀원 전원이 같은 기준으로 개발하도록 함
- 결과적으로 개발 도중 스키마 변경으로 인한 재작업 없이 통합 단계를 진행

**4. 팀 역할 분담 및 기술 지원**

| 팀원 | 담당 도메인 |
|---|---|
| **장우원 (PL)** | 매장 · CCTV 등록/관리, CCTV 실시간 관제, CCTV 이슈 · 방문객, 이상행동 유형코드, 매장 캘린더, 관리자/매장 메뉴 관리, 점주 대시보드 통계, Jetson 워커, CCTV 이슈 AI 검토 |
| 고찬영 | 회원가입 · 정보수정, SMS/메일 인증, 로그인(쿠키 JWT + Redis), 로그인 이력, 아이디/비밀번호 찾기, 고객의 소리 |
| 김승연 | 공지사항 · 1:1 문의(FAQ) 게시판, 첨부파일 관리, 챗봇 상담 및 대화 로그, 구독권 · 결제 내역 |
| 이은혜 | SMS 이미지 생성, SMS · 메일 발송/이력, 웹메일함 · 번역, AI 도면 생성, 만족도 조사 |

- 도메인별로 **기능 · 담당 테이블 · 페이지 범위를 문서로 확정**한 뒤 분담하여, 업무 경계에서 생기는 누락을 사전에 차단
- 팀원들이 처음 다루는 **Spring Boot · JPA 연관관계 매핑, REST API 설계, Git 브랜치 전략** 등에 대해 수시로 기술 지원 진행
- Agile 기반으로 일정을 관리하고, 통합과 Kubernetes 배포 자동화까지 담당

</details>

---

### 🚀 배포 자동화 — Docker + Kubernetes(minikube) + GitHub Actions (직접 구성)

프론트와 백엔드를 컨테이너로 만들어 서버의 Kubernetes(minikube)에 올리고, `main` 에 push하면 배포까지 자동으로 진행되도록 구성했습니다.

```mermaid
flowchart LR
    PUSH["git push (main)"] --> GA["GitHub Actions<br/>① Docker 이미지 빌드"]
    GA -->|"② 태그 = 커밋 SHA"| GHCR["GHCR"]
    GHCR -->|"③ SSH → kubectl apply"| K8S["minikube<br/>allimio-web · allimio-api"]
    K8S -.->|"5분 내 미기동 시<br/>rollout undo"| GA
```

<details>
<summary><b>🔍 배포 설정 상세</b></summary>

<br>

- **이미지 태그를 커밋 SHA로** — 어떤 커밋이 떠 있는지 바로 확인할 수 있고, 문제 시 특정 버전으로 되돌리기 쉽도록 구성
- **실패하면 자동 롤백** — 새 Pod가 5분 안에 정상 기동하지 않으면 `rollout undo` 로 이전 버전 복구 후 배포를 실패 처리
- **헬스 체크** — Spring 기동 시간을 기다리는 `startupProbe`, 포트가 열린 뒤에만 트래픽을 보내는 `readinessProbe`, 응답이 없으면 재시작하는 `livenessProbe` 설정
- **자원 설정** — CPU · 메모리 요청/제한을 두고, JVM 힙을 컨테이너 메모리 제한 기준으로 잡아 OOM 재시작 위험을 낮춤
- **업로드 파일 유지** — 컨테이너가 바뀌어도 첨부 파일이 남도록 서버 폴더를 노드에 상시 마운트(systemd)
- 같은 서버에서 운영 중인 다른 서비스(유형숲)의 Nginx 설정은 건드리지 않고 포트를 분리해 공존

</details>

---

### 🛠️ 직접 구현한 부분

| 영역 | 내용 |
|---|---|
| **엣지 AI (단독)** | YOLOv5s 사람 탐지, 직접 구현한 추적기로 다중 객체 추적 · `track_id` 관리, Jetson Nano 환경 세팅, OpenCV 영상 처리. 폭행 · 쓰러짐 · 무단침입 · 장시간체류는 추적 결과 기반 규칙으로, 기물파손 · 화재는 장면 기반 규칙으로 판정. 방문객 입장/퇴장 집계, 감지 결과를 AI 서버 API로 전송 |
| **AI 서버 · 모델 서빙** | H200 GPU 서버에 모델을 직접 설치 · 설정하고 서빙 환경 구성. FastAPI로 이슈 접수 API 구성, CCTV 이슈를 AI가 다시 검토하는 **AI 검토(Agent)** 기능 개발 — JSON 응답 검증, 도구 호출 상한, 반복 호출 차단, 최종 판단은 사람이 |
| **관제 도메인** | 매장 · CCTV 등록/관리, CCTV 이슈 · 방문객 목록, 이상행동 유형코드 관리, 매장 캘린더(FullCalendar), 관리자/매장 메뉴 관리(드래그앤드롭 정렬, 사이드바를 DB 메뉴로 동적 구성) |
| **점주 대시보드** | 일별 · 시간대별 방문객, 일별 이슈, 유형별 이슈 비율 차트. 회원번호를 요청 파라미터가 아닌 쿠키 JWT에서 추출해 **다른 매장 데이터 조회(IDOR)를 차단** |
| **관제 UI** | 정상(그린) · 주의(앰버) · 위험(레드) 3단계 상태 체계, 데스크톱/모바일 반응형 |
| **배포** | Dockerfile, Kubernetes 매니페스트, GitHub Actions 워크플로, 배포 가이드 문서 작성 |

`Spring Boot` `Spring Data JPA` `Oracle` `JWT` `Redis` `React 19` `TypeScript` `Vite` `Zustand` `FastAPI` `Python`
`YOLOv5` `OpenCV` `PyTorch` `Jetson Nano` `Ollama` `LangChain` `LangGraph` `ChromaDB` `BGE-M3` `WebSocket`
`Docker` `Kubernetes(minikube)` `GitHub Actions` `GHCR`

---

<a id="foresttype"></a>

## 🌳 운영 중인 개인 서비스 — 유형숲

> **[foresttype.co.kr](https://foresttype.co.kr) ・ 1인 기획 · 개발 · 배포 · 운영 ・ 2026 ・ 🟢 서비스 중**
> 저장소는 운영 중인 서비스라 비공개입니다.

유형 · 궁합 · 퀴즈 테스트를 1분 안에 하고 친구와 결과를 비교하는 테스트 플랫폼입니다.
"수익이 나는 서비스를 직접 만들어 운영해 본다"를 목표로 도메인 구매부터 배포, 검색 등록, 홍보까지 혼자 진행했습니다.

| 🧩 테스트 | 📖 읽을거리 | ✅ 채점 교차 검증 | ⚙️ 콘텐츠 추가 |
|:---:|:---:|:---:|:---:|
| **30여 종** | **20여 편** | **7,200건 · 차이 0건** | **재배포 없음** |

```mermaid
flowchart LR
    B["🌐 브라우저"] -->|HTTPS 443| N["Nginx"]
    N --> S["Spring Boot (jar 1개)<br/>React 빌드 결과 포함"]
    S -->|JPA| O[("Oracle")]
```

`Spring Boot 3.5` `Java 17` `Spring Data JPA` `Oracle` `React 19` `TypeScript` `Nginx` `Docker Compose` `GitHub Actions`

### 핵심 설계 — "테스트 = 데이터"

테스트를 추가할 때마다 코드를 짜면 운영 비용이 테스트 수에 비례해 늘어납니다.
그래서 **테스트 하나를 JSON 정의 파일 하나로 표현**하고, 서버는 채점 방식 5가지만 알도록 설계했습니다.

| 채점 타입 | 방식 |
|---|---|
| `AXIS` | 축별 점수 합의 부호 조합으로 결과 결정 (궁합 옵션 지원) |
| `TALLY` | 선택지가 결과에 표를 주고 최다 득표 결과 선택 (가중치 지원) |
| `SCORE` | 점수 합계를 구간으로 나눠 결과 결정 |
| `TRIVIA` | 정답형 퀴즈. 제한 시간, 문제 은행 무작위 출제 옵션 |
| `BALANCE` | 결과 없이 문항별 투표 비율 표시 |

- **재배포 없는 콘텐츠 추가** — 관리자 화면에 JSON을 붙여넣고 검사 후 저장하면 바로 반영
- **저장 전 검증** — 도달할 수 없는 결과, 점수 구간의 빈틈 같은 정의 오류를 검증기가 저장 단계에서 차단
- **서버 재채점** — 점수표와 정답은 API로 내려보내지 않고, 제출된 답을 서버에서 다시 채점
- **Java ↔ TypeScript 채점 로직 교차 검증** — 같은 규칙이 서버와 프론트 두 곳에 있어, 검증 도구로 7,200건을 대조해 결과 차이 0건 확인

<details>
<summary><b>🔍 직접 구현한 기능 · 배포와 운영</b></summary>

<br>

**직접 구현한 기능**
- **콘텐츠** — 테스트 30여 종(연애 · 심리 · 취미 · 직장 · 퀴즈 등), 읽을거리 20여 편, 결과별 상세 설명과 관련 테스트 추천
- **참여 · 공유** — 궁합 보기, 오늘의 퀴즈(연속 참여 기록), 점수 도전장, 친구 비교방, 카카오톡 공유, 결과별 OG 이미지와 인스타 스토리용 이미지를 서버에서 생성
- **관리자** — 테스트 편집 · 숨김, 배너 관리, 방문 통계 대시보드(퍼널 시각화)
- **통계 직접 수집** — 쿠키 없이 일별 해시로 방문을 집계하고 IP는 저장하지 않는 방식으로 구현
- **보안** — IP별 요청 제한, CSP 등 보안 헤더, CSRF 방어, 로그인 실패 잠금, 관리자 세션은 HttpOnly 쿠키 + PBKDF2
- **SEO** — robots · sitemap, 검색 엔진 등록, 초기 HTML에 정적 콘텐츠를 서버에서 렌더링

**배포 · 운영**
- **CI/CD** — 기능 브랜치 push → GitHub Actions 테스트 → main 병합 → 서버 배포 스크립트 자동 실행
- **운영 대비** — 백업 스크립트와 서버 이전 절차 문서(환경 변수 · Nginx 설정 · Oracle Data Pump) 작성
- **수익화 · 홍보** — 제휴 링크 적용, 광고 심사 대응(콘텐츠 보강 · 정책 페이지 정비), 인스타그램 릴스 제작 자동화(Python 영상 생성 스크립트)

</details>

> [!TIP]
> 실무에서 150여 개 사이트를 유지보수하며 배운 "운영 단계에서 비용이 되는 구조"를 처음부터 피하려고 한 프로젝트입니다.
> 콘텐츠 추가에 개발이 필요 없게 만든 것, 배포와 백업을 자동화한 것이 그 결과입니다.

---

<a id="climbon"></a>

## 🧗 개인 프로젝트 — CLIMB:ON
### 클라이밍 암장 검색 · 커뮤니티 · 스토어

> **1인 개발 ・ Spring Boot + React + FastAPI 3-티어 전체 ・ 2026**

클라이밍 암장을 난이도 · 지역 · 시설로 검색하고, 커뮤니티와 장비 스토어, AI 추천까지 제공하는 플랫폼입니다.
팀 프로젝트에서 익힌 구조를 **혼자서 처음부터 끝까지** 다시 만들어 보며 인증 · 결제 · AI 연동을 직접 설계했습니다.

| 저장소 | 구성 |
|---|---|
| [climb_jpa_v1](https://github.com/eong98/climb_jpa_v1) | 백엔드 (Spring Boot 3.5 · Java 21 · JPA · Oracle · Spring Security + JWT) |
| [climb_react_v1](https://github.com/eong98/climb_react_v1) | 프론트엔드 (React 19 · TypeScript · Vite · Zustand) |
| [climb_fastapi_v1](https://github.com/eong98/climb_fastapi_v1) | AI 서버 (FastAPI · LangChain · Ollama / OpenAI) |

```mermaid
flowchart LR
    R["React"] -->|REST / JWT| S["Spring Boot"]
    S -->|JDBC| O[("Oracle<br/>테이블 20개")]
    S <-->|서버 대 서버| F["FastAPI<br/>LLM · LangChain"]
```

**React는 AI 서버를 직접 호출하지 않고 항상 Spring을 거칩니다.**
- 인증 · 권한 검사를 Spring Security 한 곳에서만 처리
- AI에 넘길 데이터(리뷰, 등반일지)를 DB에서 꺼내는 주체를 Spring으로 통일
- AI 서버가 내려가도 Spring이 대체 응답을 만들어 화면이 깨지지 않음

### 핵심 설계

| 주제 | 문제 → 해결 |
|---|---|
| **난이도 정규화** | 암장마다 V등급 · YDS · French · 색상 난이도를 제각각 써서 수준별 검색이 불가능 → 네 가지 체계를 **0~100 점수 하나로 환산**해 범위 검색. 표시값(문자)과 정렬값(숫자)을 분리 저장하고, 저장값은 항상 서버가 계산 |
| **LLM 역할 분리** | 통계 계산은 Python 코드가, **해석과 코칭 문장만 LLM이** 담당 → 숫자를 지어내는 문제 방지 |
| **장애 격리** | 모든 AI 기능에 **규칙 기반 대체 로직** → LLM이 없어도 정상 응답. LLM 제공자(Ollama ↔ OpenAI)를 환경 변수 하나로 전환 |
| **인증** | 액세스 + 리프레시 토큰, 재발급 시 기존 토큰을 폐기하는 회전 방식(RTR). axios 인터셉터로 401 발생 시 자동 재발급 후 원래 요청 재시도 |
| **데이터 설계** | 암장 검색은 `EXISTS` 서브쿼리로 JOIN 중복 행에 의한 페이징 오류 방지 · 평점/리뷰 수 반정규화 후 재집계 · 주문 시점 상품명/가격 스냅샷 저장 |

<details>
<summary><b>🔍 주요 기능</b></summary>

<br>

- **암장 검색** — 난이도 범위, 지역, 유형, 시설, 영업 중 필터 / 상세(난이도 구성, 영업시간, 리뷰, AI 리뷰 요약)
- **AI** — 자연어 검색(문장을 검색 조건으로 구조화), Q&A 챗봇, 리뷰 요약 · 감성 분석, 등반일지 실력 분석 리포트, 암장 · 장비 추천
- **커뮤니티** — 게시판 5종, 댓글/대댓글, 좋아요, 첨부
- **스토어** — 상품 · 후기, 장바구니, 주문/취소(재고 연동), **토스페이먼츠 결제 승인(테스트 모드)** — 금액 검증과 중복 승인 방지 처리
- **마이페이지** — 등반일지, 월별 추이 · 난이도별 완등 분포 그래프
- **관리자** — 암장 · 회원 · 게시글 · 상품 · 주문 · 공지 관리

</details>

`Spring Boot 3.5` `Java 21` `Spring Security` `JWT` `JPA` `Oracle` `React 19` `TypeScript` `FastAPI` `LangChain` `Ollama` `OpenAI API` `토스페이먼츠`

---

<a id="work"></a>

## 💼 실무 프로젝트 — 피아트SID (2022.08 ~ 2025.06)

웹에이전시에서 **고객사 웹 서비스 신규 구축 20여 건**과 **누적 150여 개 사이트 유지보수**를 병행했습니다.
아래는 대표 6건이며, 대부분 **현재까지 실제 서비스로 운영 중인 사이트**입니다.

| 프로젝트 | 분야 | 역할 | 핵심 |
|---|---|:---:|---|
| [🛒 SEKMALL](#sekmall) | B2B 쇼핑몰 | 메인 단독 | 이카운트 ERP · 이니시스 연동 · 정책 데이터 구조 |
| [🛍️ 더푸짐](#deopujim) | B2C 쇼핑몰 | 메인 단독 | 이니시스 · 간편 로그인 · 알림톡 중복 발송 방지 |
| [🧠 한국심리학회](#kpa) | 학회 (회원 5~6만) | 서브 | 등급 · 분과 · 회비 분리 설계 |
| [⚾ 명지전문대 KBO 야구심판](#mjc) | 교육 플랫폼 | 메인 | 기수 · 정원 관리 · 수료증 발급 |
| [🎓 스펙트럼KU](#spectrumku) | 교육 + 국내외 결제 | 메인 | 이니시스 + PayPal · PG 공통 인터페이스 |
| [🏢 티케이엘리베이터 IGAD](#tkek) | 외부 시스템 연동 | 담당 | PHP 8.3 전환 중 SOAP 오류 해결 |

<a id="sekmall"></a>

### 🛒 SEKMALL — B2B 쇼핑몰 구축
**[sekmall.com](https://sekmall.com) ・ 메인 담당(단독) ・ 상용 서비스**

- 관리자(DBMS) 페이지 · 사용자 페이지 전반 개발
- 상품 관리, 거래처별 할인 구간, 쿠폰, 게시판 구현
- **이카운트 ERP 연동** — 주문 · 재고 · 정산 데이터 동기화
- **이니시스 결제 연동**
- B2B 특성상 거래처마다 단가와 할인 정책이 달라, 조건 분기로 처리하지 않고 정책 데이터 기반 구조로 분리하여 신규 거래처 추가 시 코드 수정 없이 대응하도록 설계

`PHP` `MySQL` `jQuery` `AJAX` `이카운트 ERP` `이니시스`

<a id="deopujim"></a>

### 🛍️ 더푸짐 — B2C 쇼핑몰 구축
**deopujim.com *(호스팅 종료)* ・ 메인 담당(단독)**

- 관리자 · 사용자 페이지, 상품 및 할인 관리, 게시판 개발
- **이니시스 결제** · **카카오 · 네이버 간편 로그인** 연동
- **카카오 알림톡** 연동 — 주문 · 배송 상태 변경 시 자동 발송, 상태 이력 기준 처리로 중복 발송 방지

`PHP` `MySQL` `이니시스` `카카오/네이버 로그인` `카카오 알림톡`

<a id="kpa"></a>

### 🧠 한국심리학회 — 회원 · 회비 · 결제 시스템
**[koreanpsychology.or.kr](https://koreanpsychology.or.kr) ・ 서브 담당 ・ 상용 서비스**

- 모학회 + 분과학회 통합 **회원 5~6만 명** 규모
- 회원 등급 체계, 연회비 · 가입비 정산, 결제 시스템 개발
- 학술행사 지원 · 신청 관리 기능 개발
- 분과별로 회비 정책이 달라 등급 · 분과 · 회비를 분리 설계하여 정책 변경에 대응

`PHP` `MySQL` `결제 API`

<a id="mjc"></a>

### ⚾ 명지전문대 KBO 야구심판 양성과정 — 교육 플랫폼
**[baseball.mjc.ac.kr](https://baseball.mjc.ac.kr) ・ 메인 담당 ・ 상용 서비스**

- 수강생 회원 가입 및 관리
- 교육 과정 개설 · 신청 기능, 기수 · 정원 관리
- 게시판, 수료 자격증 발급 기능 개발

`PHP` `MySQL`

<a id="spectrumku"></a>

### 🎓 스펙트럼KU — 교육 플랫폼 + 국내외 결제
**[spectrumku.com](https://spectrumku.com) ・ 메인 담당 ・ 상용 서비스**

- 회원 관리, 강의 개설 및 수강 신청 기능 개발
- **이니시스 + PayPal API 연동 구축** (국내 / 해외 결제 이원화)
- 자격증 발급 및 출력 기능 개발
- PG사별 응답 포맷과 취소 · 환불 플로우가 달라, 결제 로직을 공통 인터페이스로 추상화해 PG 추가 시 확장 가능하도록 구성

`PHP` `MySQL` `이니시스` `PayPal API`

<a id="tkek"></a>

### 🏢 티케이엘리베이터코리아 IGAD — SOAP 기반 CAD 연동
**igad-dev.tkek.co.kr ・ 담당**

| 상황 | 행동 | 결과 |
|---|---|---|
| PHP 5.x → 8.3 마이그레이션 작업 중 SOAP 통신 오류가 다수 발생 | 서버 · 자사 코드 · 외부 통신 구간으로 원인 범위를 나눠 확인 → 외부 CAD 업체 측 통신 규격 문제로 판단. 추정에서 멈추지 않고 업체와 회의를 진행해 규격을 맞추는 방향으로 합의 | 마이그레이션 완료 및 연동 정상화. 원인 범위를 먼저 좁히는 접근과 외부 업체와의 기술 커뮤니케이션을 경험 |

`PHP 8.3` `SOAP` `외부 시스템 연동`

---

<a id="stack"></a>

## 🛠️ 기술 스택

### 현재 주력 — Backend + AI

| 구분 | 내용 |
|---|---|
| **Backend** | Java 17 · 21, Spring Boot 3.5, Spring Data JPA, Spring Security, JWT, Redis, Oracle, FastAPI, WebSocket |
| **Frontend** | React 19, TypeScript, Vite, Zustand, Axios |
| **AI / LLM** | Python, Ollama, OpenAI API, LangChain, LangGraph, RAG(ChromaDB · BGE-M3), Tool Calling, Prompt Engineering |
| **Vision / Edge AI** | YOLOv5, OpenCV, PyTorch, NVIDIA Jetson Nano, 객체 추적기 직접 구현 |
| **모델 운영** | H200 GPU 서버에 모델 직접 설치 · 설정 후 서빙, LLM 제공자 전환 구조(Ollama ↔ OpenAI) |
| **DevOps** | Docker, Docker Compose, Kubernetes(minikube), GitHub Actions(CI/CD), GHCR, Nginx(HTTPS), 가비아 클라우드(VPC · 서버 · 스토리지) |
| **설계 · 리딩** | 요구사항 정의, ERD 설계, 도메인 분리, 팀 역할 분담, Agile 기반 일정 관리 |

### 실무 기반 — 웹 서비스 개발 · 운영 3년

| 구분 | 내용 |
|---|---|
| **Backend** | PHP 5.x ~ 8.3, MySQL, REST API, SOAP |
| **Frontend** | JavaScript, jQuery, AJAX, HTML5, CSS3 |
| **Server** | Linux, Apache, SSL 인증서, 서버 운영 · 장애 대응 (20여 대) |
| **결제** | 이니시스, 토스페이, PayPal |
| **ERP** | 이카운트 ERP, SAP ERP |
| **인증 / 알림 / 통계** | 네이버 · 카카오 로그인, 카카오 알림톡, SMS, Google Analytics Data API |

---

<a id="edu"></a>

## 🎓 교육 · 수상 · 자격증

### 교육

**솔데스크 — 가비아 g클라우드 기반 그룹웨어 개발자 양성과정 6회차** (2026.04 ~ 2026.10) · 🏆 **최우수상 수료**

<details>
<summary><b>커리큘럼 펼쳐 보기</b></summary>

<br>

1. JAVA 프로그래밍 — OOP, 클래스/메서드, 파일 I/O 및 CSV 처리
2. DBMS 설계 및 최적화 — SQL, 트랜잭션 관리, 데이터 분석 쿼리
3. Spring Full-Stack 웹 개발 — Spring Boot, DI/애노테이션, RESTful API 설계
4. Python 데이터 분석 & 자동화 — 모듈/패키지, Network/DBMS 연동, 분석 모듈 활용
5. 프롬프트 엔지니어링과 ChatGPT 통합 — STT, GPT 스트리밍 응답, LLM 활용
6. g클라우드 실무 — VPC, 서버 설정, Docker 및 컨테이너 관리, 클라우드 DB/스토리지
7. g클라우드 Advanced — 서버 모니터링, 보안 설정, 자동화 스크립트, CDN
8. Team 프로젝트 — Agile 설계, GitHub Actions CI/CD, Spring Boot · JPA 연동, Docker 배포

</details>

**그린컴퓨터아카데미 — UI/UX 웹디자인 · 웹퍼블리셔 과정** (2021.09 ~ 2022.02)

### 수상

| 수상일 | 내용 | 수여기관 |
|---|---|---|
| 2026.10.20 | 🏆 **최우수상** — 고용노동부 주관 직업능력개발훈련 [가비아] g클라우드 기반의 그룹웨어 개발자 양성과정 6회차, 우수한 성과로 수료 | (주)솔데스크 |

### 자격증

| 취득일 | 자격증 | 발급기관 |
|---|---|---|
| 2026.11 | 데이터분석 준전문가 (ADsP) | 한국데이터산업진흥원 |
| 2026.09 | 정보처리산업기사 | 한국산업인력공단 |
| 2026.09 | SQL 개발자 (SQLD) | 한국데이터산업진흥원 |
| 2022.03 | 웹디자인개발기능사 | 한국산업인력공단 |
| 2016.07 | 전자기능사 | 한국산업인력공단 |

**학력** — 학점은행제 정보처리학과 재학 중 (2026.08 ~) · 서울전자고등학교 전자과 졸업

---

<a id="maintenance"></a>

## 🔧 유지보수 담당 사이트

3년간 **누적 150여 개사 / 300여 개 도메인**의 웹 서비스 운영과 유지보수를 담당했습니다.
서버 환경 · PHP 버전 · 개발사가 모두 달라, 낯선 코드베이스를 빠르게 파악하고 대응하는 경험을 쌓았습니다.

| 담당 업무 | |
|---|---|
| 🖥️ 서버 운영 | Linux / Apache 웹 서버 20여 대 운영, SSL 인증서 설치 및 갱신 |
| 🚨 장애 대응 | 서비스 장애 발생 시 로그 · 환경 분석을 통한 원인 파악 및 조치 |
| ⬆️ 마이그레이션 | PHP 5.x → 8.3 버전 마이그레이션 다수 수행 (Deprecated 함수 대응, 호환성 검증) |
| 🔁 기능 개선 | 고객사 요구사항 분석을 통한 기능 개선 및 재개발 |

### 주요 고객사

| 분류 | 대표 고객사 |
|---|---|
| [**🏢 대기업 · 제조**](#mt-big) | HD현대오일뱅크, 현대케미칼, 현대쉘베이스오일, 현대오일터미널, 현대코스모, 현대리바트, 슈나이더일렉트릭코리아, 티케이엘리베이터코리아, 롯데베르살리스 엘라스토머스, 아남전자, 덕신하우징 |
| [**🎓 대학 · 교육**](#mt-univ) | 고려대학교(경영대학 · 공과대학 · 의과대학 · 보건과학대학 외), 경희대학교(경영대학원 · 글로벌미래교육원 · AI비즈니스MBA 외), 서울대학교(SSBT · SSRT 외), 명지전문대학, 경기대학교, 안양대학교, 한국원자력연구원(RCARO) |
| [**🏗️ 건설 · ERP**](#mt-const) | 신동아건설, 대지건설, 보성건설, 금강인프라건설, 정안건설, 선풍토건, 일해토건, 신흥건설 (다수 ERP 시스템 포함) |
| [**🏥 의료**](#mt-med) | 고려대학교의료원(부정맥), 삼성서울병원 순환기내과, 서울아산병원 부정맥센터, 강동미즈여성병원, 사과나무치과병원, 온세메디칼 |
| [**🤝 협회 · 학회**](#mt-assoc) | 한국심리학회, 한국석유화학협회, 한국제지연합회, 한국화학섬유협회, 한국광고주협회, 한국경영과학회, 국제경영원, 항공우주정책연구원, 공군사관학교총동창회 |
| [**🛒 쇼핑몰 · 커머스**](#mt-shop) | 에쓰오일 포인트몰 · 파트너몰, GS파트너몰, SEKMALL, 더푸짐, 한의바이오 |
| [**🏛️ 공공 · 비영리**](#mt-public) | 강북구청(생활지리정보 · 여성정보), 경주시장애인체육회, 월드비전 경기남지부 |
| [**💻 IT · 통신**](#mt-it) · [**🏭 기타**](#mt-etc) | 통신 · 솔루션 기업, 제조 · 유통 · 서비스 중소기업 다수 |

### 📋 전체 사이트 목록

<a id="mt-big"></a>

#### 🏢 대기업 · 계열사 · 제조

| 고객사 | 도메인 |
|---|---|
| (재)HD현대1%나눔재단 | `hdhyundainanum.or.kr` · `honor.hdhyundainanum.or.kr` |
| HD현대오일뱅크(주) OBP | `oilbankbiz.net` · `oilbankbiz.com` · `oilbank.co.kr` |
| HD현대오일뱅크(주) 고객자문단 | `ob.oilbank.co.kr` · `advice.oilbank.co.kr` |
| HD현대오일뱅크(주) 서울지점 | `shop.oilbankbiz.com` |
| HD현대오일뱅크 엑스티어 | — |
| (재)HD현대희망재단 | `hdhyundaihope.org` |
| 다스코리아(주) | `daskorea.co.kr` |
| 대한제지(주) | `www.daehanpaper.com` |
| (주)덕신이피씨 | `duckshin.com` · `duckshinepc.com` · `dukshinepc.com` |
| (주)덕신하우징 | `duckshin.com` · `duckshinvina.com` · `dukshinepc.com` · `dukshinhousing.com` |
| 디에스인터내셔널(주) | `dsint.net` · `duckshinint.com` |
| 롯데베르살리스 엘라스토머스(주) | `lvelastomers.com` |
| 슈나이더일렉트릭코리아(주) | `schneider-electric.co.kr` · `legacy.schneider-electric.co.kr` · `service-frame-kr.se.com` |
| 아남전자(주) | `aname.co.kr` · `anamglobal.com` · `anamworldwide.com` · `m.anamglobal.com` · `m.aname.co.kr` |
| 티케이엘리베이터코리아(주) IGAD | `igad-dev.tkek.co.kr` · `rigad-dev.tkek.co.kr` |
| 티케이엘리베이터코리아(주) TIS | `customer.tkek.co.kr` · `igad-dev.tkek.co.kr` |
| 현대네트웍스(주) | `hdnetworks.co.kr` · `flucare.co.kr` |
| (주)현대리바트 | `shop.oilbankbiz.com` |
| 현대쉘베이스오일(주) | `hsbaseoil.co.kr` · `hsbaseoil.com` |
| 현대오일터미널(주) | `www.oilterminal.co.kr` |
| 현대케미칼(주) | `www.hyundaichemical.co.kr` |
| 현대코스모(주) 서울지점 | `hyundaicosmo.com` |

<a id="mt-univ"></a>

#### 🎓 대학 · 교육 · 연구기관

| 고객사 | 도메인 |
|---|---|
| 경기대학교 | `kgumie.com` |
| 경희대학교 AI 비즈니스MBA | `aimba.khu.ac.kr` · `smartlab.khu.ac.kr` |
| 경희대학교 경영대학원 | `golf.khu.ac.kr` · `asp.khu.ac.kr` · `wmba.khu.ac.kr` · `khmbachina.khu.ac.kr` · `mil.khu.ac.kr` · `ceo.khu.ac.kr` · `khmba.khu.ac.kr` · `emba.khu.ac.kr` · `wamp.khu.ac.kr` |
| 경희대학교 경영연구원 | `mri.khu.ac.kr` |
| 경희대학교 국제대학원 | `gsp.khu.ac.kr` |
| 경희대학교 글로벌미래교육원 | `kaca.khu.ac.kr` · `cce.khu.ac.kr` · `ccea.khu.ac.kr` · `ccek.khu.ac.kr` · `practicaldance.khu.ac.kr` · `klc.khu.ac.kr` · `air.khu.ac.kr` · `beauty.khu.ac.kr` · `mamp.khu.ac.kr` |
| 경희대학교 빅데이터응용학과 | `bigdata21.khu.ac.kr` · `bk21bigdata.khu.ac.kr` |
| 경희대학교 일본로컬문화연구회 | `japanlocal.khu.ac.kr` |
| 경희대학교 총동문회(경영대학원) | `kyungheemba.com` |
| 고려대학교 KU-KIST융합대학원 | `kukistschool.korea.ac.kr` |
| 고려대학교 MRC 마이오카인 융합연구센터 | `myokinemrc.korea.ac.kr` |
| 고려대학교 VLSISP Lab. | `vlsisp.korea.ac.kr` |
| 고려대학교 건축학과 | `archi.korea.ac.kr` |
| 고려대학교 건축학과 교우회 | `kua1964.com` · `kua1964.kr` |
| 고려대학교 경영대학 | `biz.korea.ac.kr` · `kubsrankings.korea.ac.kr` · `www.s3-asiamba.com` · `esg.korea.ac.kr` · `www.aicg.org` |
| 고려대학교 공과대학 | `eng.korea.ac.kr` |
| 고려대학교 공학대학원 | `enggra.korea.ac.kr` · `ceo.korea.ac.kr` |
| 고려대학교 기계공학부 | `me.korea.ac.kr` |
| 고려대학교 기업산학연협력센터 | `uric.korea.ac.kr` |
| 고려대학교 대학원혁신본부 | `graduate.korea.ac.kr` |
| 고려대학교 미디어대학 | `mediacom.korea.ac.kr` |
| 고려대학교 반도체공학과 | `se.korea.ac.kr` |
| 고려대학교 보건과학대학 | `chs.korea.ac.kr` · `bmeng.korea.ac.kr` · `bsm.korea.ac.kr` · `hes.korea.ac.kr` · `hpm.korea.ac.kr` |
| 고려대학교 아세아문제연구원 | `asiaticresearch.org` |
| 고려대학교 의과대학 | `kumstp.korea.ac.kr` |
| 고려대학교 인권·성평등센터 | `humanrights.korea.ac.kr` |
| 고려대학교 전기전자공학부 | `ee.korea.ac.kr` |
| 고려대학교 지속가능원 | `sustainability.korea.ac.kr` · `kusr.korea.ac.kr` · `kusso.korea.ac.kr` |
| 고려대학교 차세대통신학과 | `ce.korea.ac.kr` |
| 고려대학교산학협력단 | `kukistschool.korea.ac.kr` |
| 명지전문대학 MRCC | `mrcc.mjc.ac.kr` |
| 명지전문대학 야구심판양성과정 | `baseball.mjc.ac.kr` |
| 명지전문대학 조기취업형계약학과 | `early.mjc.ac.kr` |
| 명지전문대학 평생교육원 | `edu.mjc.ac.kr` · `sv80.fiart.kr` · `baseball.mjc.ac.kr` · `early.mjc.ac.kr` |
| 서울대학교 Advanced Energy Materials Lab | `energylab.snu.ac.kr` |
| 서울대학교 SSBT (차세대이차전지) | `ssbt.snu.ac.kr` |
| 서울대학교 SSRT | `ssrt.snu.ac.kr` |
| (주)스펙트럼케이유 | `spectrumku.com` |
| 안양대학교 평생교육원 | `ay.fiart.kr` |
| 한국원자력연구원(RCARO) | `e-campus.rcaro.org` |

<a id="mt-const"></a>

#### 🏗️ 건설 · ERP · 주택

| 고객사 | 도메인 |
|---|---|
| 가나철거공사 | `gn7904.com` |
| 금강인프라건설(주) | `kgcon.kr` · `erp.kgcon.kr` |
| (주)대지건설 | `daejienc.co.kr` · `daejienc.com` · `erp.daejienc.com` |
| (주)도담이앤씨종합건축사무소 | `dodam.fiart.kr` |
| 동화예건(주) | `dw.inhuedeco.co.kr` |
| 리코이엔씨주식회사 | `byuksong.co.kr` · `reeco.co.kr` |
| 보성건설(주) | `bosung21.com` |
| 삼구건설(주) | `39c.co.kr` |
| 삼삼엔지니어링(주) | `samsam.biz` |
| 서울대역편백숲1차지역주택조합 | `healing-state.co.kr` · `healingstate.co.kr` |
| 선주토건(주) | `sunjoo21.co.kr` |
| 선풍토건(주) | `sunpoong.co.kr` · `erp.sunpoong.co.kr` |
| 신길5동지역주택조합 | `singil5.com` |
| 신동아건설(주) | `sdaconst.co.kr` · `familie.co.kr` · `m.sdacon.co.kr` · `familieapt.co.kr` · `m.familie.co.kr` |
| 신산SS토건(주) | `sinsan.co.kr` |
| (주)신흥건설 | `shin-heung.com` · `shdnc.co.kr` |
| 씨티에스엔지니어링(주) | `ctseng.com` |
| 역북지역주택조합 | `yukbuk.co.kr` |
| (유)우양자원 | `wy-recycling.kr` · `erp.wy-recycling.kr` |
| (주)이본종합건설 | `pajuhuton.com` · `pajuhuton.co.kr` |
| (주)인터크레존 | `daelim-acrotel.co.kr` |
| (주)인휴 | `inhuedeco.co.kr` · `ih.inhuedeco.co.kr` |
| (주)일해토건 | `ilhae21.com` · `erp.ilhae21.com` |
| (주)정안건설 | `jaenc.kr` · `erp.jaenc.kr` |
| 주식회사 제이앤피하우징랜드 | — |
| 지에스건설(주) | `gongse.co.kr` |
| (주)커뮤니케이션소리 | `lucebr.co.kr` · `botanicparktower.co.kr` · `healing-state.co.kr` · `metrocity2.co.kr` · `wg3.co.kr` · `biz.hausd.co.kr` · `botanicparktower2.net` · `familie-sp.co.kr` · `ryumatower.co.kr` · `mabukutovill.co.kr` · `botanicparktower3.com` |
| 커뮤니케이션즈 리치(주) | `botanicparktower.co.kr` |
| (주)포유 | `famille-gangdong.co.kr` · `viewsky.co.kr` |
| (주)한성리소스산업 | `erp.hs-recycling.com` |
| 한신자원산업 | `h-shin.kr` |

<a id="mt-med"></a>

#### 🏥 의료 · 병원 · 한의원

| 고객사 | 도메인 |
|---|---|
| 강동미즈여성병원 | `gmh.or.kr` |
| 고대 심장혈관 연구소 | `cwri.co.kr` |
| 고려대학교의료원 (부정맥) | `ep.kumc.or.kr` · `korea-heartrhythm.com` |
| 고려대학교의료원 (흉통) | `koreaheart.co.kr` |
| 금천수병원 | — |
| 김주성한의원 | `kjsclinic.co.kr` |
| 노메스한의원 | `nomes.seeok.co.kr` |
| 당큐(한방당뇨) | `dangclinic.co.kr` |
| 랩케어진단검사의학과의원 | `labcare.kr` |
| 사과나무치과병원 | `appledental.kr` · `miraeassetshopping.com` · `hanwhashopping.com` |
| 사하한의원 | `sahaclinic.co.kr` · `antipain.net` · `energyclinic.kr` |
| 삼성서울병원 순환기내과 | `arrhythmia.co.kr` |
| 신진메딕스(주) | `diakey.com` |
| 아산병원부정맥센터 | `amc-heartrhythm.com` |
| 영도한의원 | `ydh.kr` · `china.ydh.kr` |
| (주)온세메디칼 | `onsemedical.co.kr` · `medtrics.co.kr` · `heart.pe.kr` · `clamed.co.kr` · `arrhythmia.co.kr` · `insui.co.kr` · `ercline.com` · `dainmd.com` · `snamd.com` · `saeronnetworks.com` |
| 정원한의원 | `stepdiet.net` · `stepdiet.co.kr` |
| 지에이시(GAC) 닥터아토앤비 | `atopyskin114.com` |
| 평강한의원 | `daligra.com` · `55clinic.com` · `seeok.co.kr` · `daligra.co.kr` |
| (주)하니에이엠씨 (하니동물병원) | `dogdr.co.kr` · `animaltrap.co.kr` |
| 한방당뇨네트워크 | `dangclinic.com` |
| (주)한방케어 | `hanbangcarecar.co.kr` · `10care.co.kr` · `carecar.co.kr` |
| 한상훈한의원 | `dr-han.co.kr` |
| 한중한의원 | `hjclinic.co.kr` |

<a id="mt-assoc"></a>

#### 🤝 협회 · 학회 · 재단

| 고객사 | 도메인 |
|---|---|
| 공군사관학교총동창회 | `kafaaa.or.kr` |
| 공군인터넷전우회(로카피스) | `rokafis.or.kr` · `kafi.net` |
| 공군전우회 | `airforce.ne.kr` |
| (사)국제경영원 | `m.imi.or.kr` · `imi.or.kr` · `newhrd.fiart.kr` · `m.newhrd.com` · `newhrd.com` · `imilec.or.kr` · `forum.imi.or.kr` · `online.imi.or.kr` · `newhrd.net` · `member.imi.or.kr` |
| (사)대한민국공군발전협회 | `arokaf.co.kr` |
| (사)로카피스생활체육회 | `rokafis.com` |
| 재단법인 무봉 | `mubong.org` |
| 서울시광역심리지원센터 | `koreanpsychology.or.kr` · `mt.koreanpsychology.or.kr` |
| (사)성무안보연구소 | `www.srins.re.kr` |
| 성우안보전략연구원 | `www.starflag.or.kr` |
| (재)한경협중소기업협력센터 | `www.fkilsc.or.kr` |
| 한국RC협의회 | `krcc.or.kr` · `hichem.or.kr` · `aprcc2019.com` |
| (사)한국가스연맹 | `kgu.or.kr` |
| (사)한국경영과학회 | `komsri.kr` · `komsri.co.kr` · `komsri.or.kr` |
| 한국과학기술출판협회 | `kstpa.or.kr` · `mall.kstpa.or.kr` |
| (사)한국광고주협회 | `kaa.or.kr` |
| 한국당뇨협회 | `dangnyo.or.kr` |
| (재)한국문화예술진흥재단 | `koracf.or.kr` |
| 한국석유화학협회 | `kpia.or.kr` · `ilovechem.kr` · `ilovechem.co.kr` |
| 한국소비자광고심리학회 | `kscap.co.kr` |
| (사)한국심리학회 | `koreanpsychology.kr` · `koreanpsychology.or.kr` |
| (사)한국심리학회 재난심리위원회 | `dp.koreanpsychology.or.kr` |
| (사)한국의료행정실무협회 | `simsa.kr` · `cyber.simsa.kr` · `simsa.fiart.kr` |
| 한국제지연합회 | `paper.or.kr` · `ilovepaper.org` |
| (재)한국지식재산관리재단 | `kipf.or.kr` |
| 한국출판인산악회 | `kpmclub.com` |
| 한국화학산업연합회 | `kocic.or.kr` |
| 한국화학섬유협회 | `kcfa.or.kr` |
| 한국화학소재기술연구조합 | `chemtra.or.kr` |
| 한의부항학회(한의바이오) | `k-act.or.kr` |
| 사단법인 항공우주정책연구원 | `kapi.or.kr` |

<a id="mt-shop"></a>

#### 🛒 쇼핑몰 · 커머스

| 고객사 | 도메인 |
|---|---|
| GS파트너몰 (한백산) | `with-partnermall.com` |
| 고려콜렉션 | `korea-col.co.kr` |
| (주)그로넷테크놀러지 | `giftzone.oilbankcard.com` |
| 다앤미 | `55diet.com` |
| 더푸짐주식회사 | `deopujim.com` · `inifood.co.kr` |
| 미인나라 | `mi-in.co.kr` · `miinsoo.com` · `m.mi-in.co.kr` |
| 성준전기(주) | `sungjoon.co.kr` · `mall.sungjoon.co.kr` |
| (주)세계로물산 | `plows.co.kr` · `isaacfood.co.kr` |
| (주)시루산 | `siru.co.kr` |
| (주)에스엔유티씨엔티 | `sekmall.com` · `eocrmall.com` · `snutcnt.com` · `sekmall.co.kr` |
| 에쓰오일 파트너몰 (한백산) | `s-partner.s-oil.com` |
| 에쓰오일 포인트몰 (한백산) | `soil.hbsan.com` · `mall.s-oilbonus.com` · `intranet.hbsan.com` |
| 올웨이즈앤애프앤비(주) | `drstuarts.co.kr` · `drstuartshop.co.kr` |
| 웰리스다이어트(쑥나린) | `ssuknarin.com` |
| 유한메카트로닉스(주) | `mall.yu-han.co.kr` |
| (주)이솝 | `ysop.co.kr` · `mall.ysop.co.kr` |
| 청풍인삼 | — |
| 탐나는아동복탑랜드상가운영회 | `seoultopland.co.kr` |
| (주)하나일렉트릭 | `www.hnec.co.kr` · `mall.hnec.co.kr` |
| (주)한백산 | `siru.co.kr` · `sirusan.co.kr` · `jtrading.co.kr` · `hbsan.com` · `shop.oilbankbiz.com` · `intranet.hbsan.com` · `elohas.co.kr` · `shop.hbsan.com` |
| (주)한의바이오 | `dr-yakcho.co.kr` · `hanibio.kr` · `hanibio.co.kr` · `dr-yakcho.com` |

<a id="mt-public"></a>

#### 🏛️ 공공 · 비영리

| 고객사 | 도메인 |
|---|---|
| 강북구청(생활지리정보) | `wgis.gangbuk.seoul.kr` |
| 강북구청(여성정보) | `women.gangbuk.go.kr` |
| 경주시장애인체육회 | `gyeongjusad.or.kr` |
| 달빛소리 영농조합법인 | `mv01.co.kr` |
| 모새골 | `heart.pe.kr` |
| 생명교회 | `lifegiving.or.kr` |
| 월드비전 경기남지부 | `wvgyeonggi.or.kr` |
| 이웃사랑임대사랑 사회적협동조합 | `이웃사랑임대사랑.kr` |

<a id="mt-it"></a>

#### 💻 IT · 통신

| 고객사 | 도메인 |
|---|---|
| SAMKOO Vina | `samkoo.fiart.kr` |
| (주)고우넷 | `itsm.gownet.com` |
| (주)네트인 | `netin.kr` |
| 노블레스싱글텔 | `nbtel.co.kr` |
| 주식회사 다우시스 | `polynaru.com` · `dowsys.co.kr` · `dowsys.net` |
| (주)드림텔레시스 | `dtsys.kr` |
| (주)디에스엘 | `globaldsl.co.kr` |
| (주)디텍 | `incdt.net` |
| (주)벨루션네트웍스 | `bellution.com` |
| (주)비와이넷플러스 | — |
| (주)비포시스템 | `bfsystem.kr` · `be4.co.kr` · `mgit.co.kr` |
| 새론네트웍스 | `saeronnetworks.com` |
| 서경정보통신 | `kt-megapass.net` |
| (주)씨엘뱅크 | `pluscar.clb.co.kr` · `clb.co.kr` |
| 아이디비넷 주식회사 | `yesas.co.kr` |
| 애니콤정보통신(주) | `anycomm.net` |
| (주)에이치티엠 | `like.htmco.kr` · `ho.htmco.kr` · `han.dreamit.kr` · `dtsys.kr` · `internet-korea.kr` · `lucky7.co` |
| 온넷시스템 | `dainmd.com` |
| (주)유니디아 | `unidia.co.kr` · `summit-tech.co.kr` |
| (주)유엔터스 | `uenters.com` |
| (주)이슈텔레콤 | `is-telecom.co.kr` |
| (주)이알씨라인 | `ercline.com` |
| 인스유아이 | `dainmd.com` |
| (주)지앤티글로벌 | `gntglobal.com` |
| (주)컴투프리테크 | `comtopritech.co.kr` |
| (주)케이티엘솔루션 | `kt-service.co.kr` |
| (주)크레온유니티 | `icreon.co.kr` |
| (주)텔레컨스 | `telecons.co.kr` · `mapzin.co.kr` · `rubie.co.kr` · `mcon-service.azurewebsites.net` |
| (주)티에스비즈텍 | `tsbiz.net` |
| 피아트SID(주) | `fiart.net` · `ezgw.fiart.kr` · `ezhrms.fiart.kr` · `easyerp.kr` · `fiart.kr` · `sm.fiart.kr` · `gw.fiart.kr` · `message.fiart.kr` |
| (주)피아트코리아 | `fiart.co.kr` |
| 피지피기술(주) | `pgptech.co.kr` |
| (주)하이큐시스템 | `hpsvc.kr` · `hiqsys.co.kr` · `hpzone.co.kr` |
| (주)한국기독교정보 | `christland.net` · `christinfo.co.kr` |
| 해피텔레콤 | `happy-tel.com` · `hms.happy-tel.com` |
| 혜성씨앤씨(주) | `hscnci.com` |
| (주)휴먼아이티 | — |

<a id="mt-etc"></a>

#### 🏭 중소기업 · 기타

| 고객사 | 도메인 |
|---|---|
| JPC오토모티브 | `jwpre.com` |
| 강아지농장 | `skpet.co.kr` |
| 군자출판사(주) | `koonja.co.kr` · `smarteduk.co.kr` · `smarteduk.com` · `www.medicalpictures.co.kr` · `www.mediteriumart.com` · `www.mediteriumart.co.kr` |
| 귀천 주식회사 | `1668-0000.co.kr` · `1668-0000.com` · `1668-0000.net` |
| 글로북스 | `gbooks.kr` |
| 눈치코치 | `seeok.co.kr` · `s-ok.co.kr` · `m.seeok.co.kr` |
| 대명리프트 | `dmrental.co.kr` |
| (주)더블유오케이 | `romadalgujitour.com` |
| (주)돌엔돌 | `doln.net` |
| 동광기연(주) | `dktec.co.kr` |
| 동광리어유한회사 | `dklear.com` |
| (주)디앤에프 | `decknfuture.com` |
| (주)디자인벽지 | `designwallpaper.co.kr` |
| (주)디케씨코퍼레이션 | `dkcor.com` |
| 디피알파트너(주) | `dpr.or.kr` |
| (주)모노커뮤니케이션즈 | `mono.co.kr` |
| (주)미디어비엠코리아 | `gogobm.co.kr` · `gogobm.com` · `gogobm.net` · `gogobm.kr` |
| (주)버킷인터내셔날 | `bucketint.co.kr` |
| 법무법인 온누리 | `onnurilaw.com` |
| 보임서비스(주) | `voimservice.com` |
| 주식회사 비앤드브이 | `multiflooring.com` · `floorcovering.co.kr` · `flooringcatalogue.com` |
| 삼주공인노무사사무소 | `sjoffice.co.kr` |
| (주)세문 | `semun.co.kr` |
| (주)쉬스케미칼컨설팅 | `sheschem.com` · `sheschem.co.kr` · `sheschem.kr` · `loa.sheschem.com` |
| 씨엠알기술연구원(주) | `cmr.or.kr` |
| 아티크스튜디오 주식회사 | `artiquestudio.co.kr` |
| (주)양음스탁119 | `st119.com` |
| (주)에너넷 | `iener.net` |
| (주)에스에이치글로벌 | `www.shglobal.kr` · `www.shglobal.co.kr` · `shglobal.co.kr` · `dktec.co.kr` · `hrms.shglobal.kr` |
| (주)에이엔케이이노베이션 | `ankinnovation.com` |
| (주)엘제이하이테크 | `lj-hitech.co.kr` |
| 영천레포츠(주) | `www.exposkyfly.co.kr` |
| 유벨라 | `ubella.co.kr` · `ubella.kr` |
| 주식회사 이던인터내셔날 | `eathun.co.kr` |
| (주)제이엔커뮤니케이션즈 | `ilovechem.kr` · `ilovechem.co.kr` |
| 제이와이커스텀(주) | `jycustom.com` · `jymap.co.kr` |
| (주)제이원모터스 | `hondacarsj-one.co.kr` |
| 지엔지주식회사 | `gng-steel.co.kr` |
| (주)지투디앤씨 | `g2dnc.co.kr` · `g2dnc.com` · `goldenfeetcnd.co.kr` |
| (주)트라이텍코리아 | `triteckorea.co.kr` |
| 티엔에스슈퍼데크 | `tnssuperdeck.com` |
| (주)파블로항공 | `www.pabloair.com` |
| 폰타나리조트 | `fontana-resort.co.kr` · `fontana-resort.kr` |
| 한국건드릴(주) | `gundrill.co.kr` |
| 한국김치플랜트산업 주식회사 | `kimchiplant.co.kr` · `kimchimachine.co.kr` |
| (주)한국이엔아이인터네셔날 | `messeworld.co.kr` |
| (주)한국티이아이 | `teikorea.com` |
| (주)한산기연 | `hansaneng.co.kr` |
| (주)한성로지스 | `hs-logis.co.kr` |
