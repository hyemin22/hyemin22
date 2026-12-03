<div align="center">

<a href="https://hyemin-portfolio-3o5.pages.dev/">
  <img width="800" src="https://github.com/user-attachments/assets/d8cdbbe0-7cc5-43f5-8f1d-9ce5b6b7ba71" alt="안혜민 포트폴리오 첫 화면" />
</a>

<a href="#경험과-수상"><img width="32%" src="https://github.com/user-attachments/assets/61c0a046-f0a2-41b0-a864-a4b3ed162eca" alt="보유 자격 3종 · 정보처리기사, SQLD, ADsP" /></a>
<a href="#-eyes-on-u"><img width="32%" src="https://github.com/user-attachments/assets/b8af2146-1b61-4e9d-bbfd-77a0fca54081" alt="Eyes On U · 사건 10건 조회 API 요청 10회에서 1회로 감소" /></a>
<a href="#-기억담아"><img width="32%" src="https://github.com/user-attachments/assets/65af4931-fe87-449e-a6d4-64c0f42a7559" alt="기억담아 · Spring Boot REST API 60개 이상 구현" /></a>

[**포트폴리오 바로 보기 ↗**](https://hyemin-portfolio-3o5.pages.dev/)

[프로젝트](#프로젝트) · [기술 스택](#기술-스택) · [경험과 수상](#경험과-수상) · [GitHub 활동](#github-활동)

</div>

## 프로젝트

### 🩵 Eyes On U

**AIoT 기반 실종자 탐색 관제 시스템**

`Backend` · `Database` · `Infrastructure`  
**기술 스택** · Spring Boot · MySQL · Spring Security · RabbitMQ · WebSocket

> **사건 10건 조회 시 API 요청 10회 → 1회**  
> 관제 화면에서 사건별로 조회하던 영상 분석 작업을 Bulk API로 한 번에 가져오도록 개선했습니다.

<div align="center">

<a href="https://hyemin-portfolio-3o5.pages.dev/#eyes">
  <img width="650" src="https://hyemin-portfolio-3o5.pages.dev/wp/eyes_route.webp" alt="Eyes On U 관제 화면과 추정 동선" />
</a>

</div>

<details>
<summary>구현 상세 보기</summary>

CCTV, AI 서버, Backend, 관제 시스템이 연결되는 환경에서
**데이터 흐름과 시스템 간 API 구조를 설계했습니다.**

* 실종 사건 · CCTV · 탐색 조건 · 후보 · 분석 작업 등 주요 도메인 설계
* 현장 이벤트를 그대로 저장하지 않고 인증된 장치인지, 탐색 대상 CCTV인지 등을 검증한 뒤 후보 데이터로 관리
* 재전송 및 동시 요청 상황에서도 데이터가 어긋나지 않도록 **멱등성·동시성 고려**
* 사건별 분석 작업을 각각 조회하던 구조에서 반복 API 요청 문제 발견
* 여러 사건 ID를 한 번에 조회하는 **Bulk API로 개선**
* 사건 10건 조회 기준 API 요청 **10회 → 1회**
* Backend ↔ AI 간 API 해석 차이를 줄이기 위해 **요청·응답 규격 및 테스트 기준 문서화**

</details>

---

### 🧡 GSCode

**GS칼텍스 기업연계 프로젝트 · AI 기반 사내 업무 앱 개발·배포 플랫폼**

`AI 에이전트 Skill` · `개발 가드레일`  
**기술 스택** · Claude Code · Codex · MCP · Trivy

> **GS칼텍스 최종 시연 완료**  
> 현업 사용자가 AI와 업무 앱을 기획하고, 사내 규칙을 확인한 뒤 배포를 요청하는 흐름을 구현했습니다.

<div align="center">

<a href="https://hyemin-portfolio-3o5.pages.dev/#gs">
  <img width="650" src="https://hyemin-portfolio-3o5.pages.dev/wp/gs_screens.webp" alt="GSCode 플러그인과 배포 포털 진행 화면" />
</a>

</div>

<details>
<summary>구현 상세 보기</summary>

- 기획 Skill과 관리자 문의 Skill을 작성하고, Claude Code와 Codex에서 동일한 절차를 따르도록 구성했습니다.
- 복수 선택 질문에 응답할 수 있는 선택 UI를 MCP 서버로 구현했습니다.
- 확인용 배포 전에 Trivy로 의존성 취약점을 검사하도록 구성했습니다.
- 승인 단계에서는 도구 호출 흐름에서 사용자 확인을 받도록 설계했습니다.

</details>

---

### 💚 SnapEat

**사진 기반 식사 기록 및 AI 영양 분석 서비스**

`Frontend`  
**기술 스택** · Vue.js · Vite · Vitest · MSW

> **목록 조회와 일시적 API 장애 대응**  
> Cursor Pagination과 502 재시도 정책을 적용하고, Vitest와 MSW로 API 상태별 화면을 검증할 수 있는 환경을 구성했습니다.

<div align="center">

<a href="https://hyemin-portfolio-3o5.pages.dev/#snap">
  <img width="650" src="https://hyemin-portfolio-3o5.pages.dev/wp/snap_proto.webp" alt="SnapEat 홈 화면 프로토타입" />
</a>

</div>

<details>
<summary>구현 상세 보기</summary>

* Vue 3 기반 화면 구현 및 Backend API 연동
* 대량 데이터 조회를 위한 **Cursor Pagination** 적용
* 일시적인 서버 장애 상황을 고려해 **502 Retry 정책** 적용
* Vitest · MSW 기반 테스트 환경 구성
* 서버에서 관리되는 데이터와 사용자 선택값을 분리해 상태 관리
* 로딩 · 오류 · 빈 데이터 등 API 상태에 따른 UI 처리

</details>

---

### 💙 TrendIn

**국내외 키워드의 언급량 추이와 국가별 확산을 보여주는 트렌드 분석 서비스**

`프론트엔드 주도` · `국가별 조회 API 구현`  
**기술 스택** · React · TypeScript · TanStack Query · Spring Boot

> **SSAFY 특화 프로젝트 우수상 · 서울 1반 2등**  
> 여러 요청에서 동시에 토큰을 재발급할 때 정상 사용자가 로그아웃되는 문제를 해결했습니다.

<div align="center">

<a href="https://hyemin-portfolio-3o5.pages.dev/#trend">
  <img width="650" src="https://hyemin-portfolio-3o5.pages.dev/wp/trend_home.webp" alt="TrendIn 키워드 트렌드 분석 홈 화면" />
</a>

</div>

<details>
<summary>구현 상세 보기</summary>

- 로그인·온보딩 화면과 국가별 트렌드 지도를 구현하고, 국가 기준으로 데이터를 조회하는 API를 추가했습니다.
- TanStack Query로 데이터를 캐싱하고 로딩·오류·빈 결과를 화면에서 구분했습니다.
- 동시 요청에서 토큰 재발급 Promise를 공유하고, 네트워크 오류와 토큰 거절을 구분해 세션을 처리했습니다.

</details>

---

### 💜 기억담아

**가족의 일상과 추억을 기록하고 공유하는 커뮤니티 서비스**

`Backend Lead` · `Android` · `Planning`  
**기술 스택** · Spring Boot · JPA · MySQL · AWS EC2 · Android

> **REST API 60개 이상 구현**  
> 가족 단위 데이터 공유 범위를 설계하고, 삭제 책임에 맞춰 ERD와 트랜잭션 경계를 정리했습니다.

<div align="center">

<a href="https://hyemin-portfolio-3o5.pages.dev/#gd">
  <img width="650" src="https://hyemin-portfolio-3o5.pages.dev/wp/gd_cover.webp" alt="기억담아 미션 만들기와 관리 화면" />
</a>

</div>

<details>
<summary>구현 상세 보기</summary>

기획부터 데이터 모델링, API 구현, 배포까지
**서비스 백엔드 전반을 담당했습니다.**

* 사용자 · 가족 · 앨범 · 일기 · 위시리스트 · 게시글 등 주요 도메인 설계
* 가족 ID를 기준으로 가족 구성원 간 데이터 공유 범위 설계
* Spring Boot 기반 **REST API 60+ 구현**
* 게시글 삭제 과정에서 잘못된 FK Cascade 설정으로 상위 앨범까지 삭제되는 문제 발견
* 단순 Cascade 수정이 아닌 **데이터 소유 관계와 삭제 책임을 기준으로 ERD 재설계**
* 앨범과 일기 등 연관 데이터 변경이 하나의 작업 단위로 처리되도록 **트랜잭션 경계 정의**
* AWS EC2 기반 서버 배포

🏆 **한국멀티미디어학회 Best Paper Award**
📄 **Software Copyright C-2024-055425**

</details>

## 기술 스택

| 분야 | 사용 기술 |
| --- | --- |
| <img src="https://img.shields.io/badge/%EB%B0%B1%EC%97%94%EB%93%9C-4F46A5?style=flat" alt="백엔드" /> | **Java** · **Spring Boot** · Spring Security · JPA / Hibernate |
| <img src="https://img.shields.io/badge/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4%20%C2%B7%20%EC%9D%B8%ED%94%84%EB%9D%BC-15557A?style=flat" alt="데이터베이스 · 인프라" /> | **MySQL** · **AWS EC2** · Jenkins |
| <img src="https://img.shields.io/badge/%ED%94%84%EB%A1%A0%ED%8A%B8%EC%97%94%EB%93%9C%20%C2%B7%20%EB%AA%A8%EB%B0%94%EC%9D%BC-126855?style=flat" alt="프론트엔드 · 모바일" /> | **Vue.js** · Android |
| <img src="https://img.shields.io/badge/%ED%98%91%EC%97%85-52617A?style=flat" alt="협업" /> | **Git** · GitLab · Notion |

<details>
<summary>설계와 구현에서 중요하게 보는 것</summary>

- **데이터 정합성** · 데이터의 관계와 변경 책임을 명확하게 설계합니다.
- **API 설계** · 시스템 간 계약과 데이터 흐름을 명확하게 정의합니다.
- **트랜잭션** · 여러 변경 작업이 안전하게 처리되는 경계를 고민합니다.
- **유지보수성** · 기능 구현 이후의 운영과 확장까지 고려합니다.

</details>

## 경험과 수상

### 자격 · 어학

<img src="https://img.shields.io/badge/%EC%A0%95%EB%B3%B4%EC%B2%98%EB%A6%AC%EA%B8%B0%EC%82%AC-5143A6?style=for-the-badge" alt="정보처리기사" /> <img src="https://img.shields.io/badge/SQLD-8050AD?style=for-the-badge" alt="SQLD" /> <img src="https://img.shields.io/badge/ADsP-226785?style=for-the-badge" alt="ADsP" /> <img src="https://img.shields.io/badge/TOEIC%20Speaking-AL-15557A?style=for-the-badge" alt="TOEIC Speaking AL" />

### 수상 · 등록

> 🏆 **SSAFY 특화 프로젝트 우수상** · 서울 1반 2등  
> 🏆 **한국멀티미디어학회 Best Paper Award** · 2024.11  
> 📄 **소프트웨어 저작권 등록 C-2024-055425** · 2024.12

### 활동 · 학력

| 기간 | 경험 |
| --- | --- |
| **2026.01 ~ 2026.12** | Samsung Software·AI Academy For Youth **15기** |
| **2025.09 ~ 2025.10** | **Toss Vision Assistant** |

🎓 **서울여자대학교** · 디지털미디어학과 · 소프트웨어융합학과 복수전공

## GitHub 활동

<a href="https://github.com/hyemin22#js-contribution-activity-description"><img src="https://img.shields.io/badge/%EA%B8%B0%EC%97%AC%20%EA%B7%B8%EB%9E%98%ED%94%84%20%EB%B3%B4%EA%B8%B0%20%E2%86%93-246051?style=for-the-badge" alt="기여 그래프 보기 ↓" /></a>
<a href="https://github.com/hyemin22?tab=repositories"><img src="https://img.shields.io/badge/%EC%A0%80%EC%9E%A5%EC%86%8C%20%EB%91%98%EB%9F%AC%EB%B3%B4%EA%B8%B0%20%E2%86%97-233A64?style=for-the-badge" alt="저장소 둘러보기 ↗" /></a>
