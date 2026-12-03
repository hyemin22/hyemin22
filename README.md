<div align="center">

# Hyemin Ahn

<a href="https://hyemin-portfolio-3o5.pages.dev/">
  <img width="280" src="https://img.shields.io/badge/%ED%8F%AC%ED%8A%B8%ED%8F%B4%EB%A6%AC%EC%98%A4%20%EB%B0%94%EB%A1%9C%20%EB%B3%B4%EA%B8%B0%20%E2%86%97-4338CA?style=for-the-badge" alt="포트폴리오 바로 보기 ↗" />
</a>

### Backend Developer · Java & Spring Boot

데이터의 흐름과 정합성을 고민하며
**안정적으로 운영할 수 있는 서비스를 만드는 개발자입니다.**

<br>

<img src="https://img.shields.io/badge/Backend-Java%20%7C%20Spring%20Boot-6DB33F?style=flat-square"/>
<img src="https://img.shields.io/badge/Interest-Data%20Integrity-6366F1?style=flat-square"/>
<img src="https://img.shields.io/badge/Focus-API%20%26%20Database-3B82F6?style=flat-square"/>

</div>

<br>

## ✦ Featured Projects

<div align="center">

<a href="https://github.com/hyemin22/REPO_NAME_1">
  <img width="48%" src="https://github-readme-stats.vercel.app/api/pin/?username=hyemin22&repo=REPO_NAME_1&theme=transparent&hide_border=false"/>
</a>

<a href="https://github.com/hyemin22/REPO_NAME_2">
  <img width="48%" src="https://github-readme-stats.vercel.app/api/pin/?username=hyemin22&repo=REPO_NAME_2&theme=transparent&hide_border=false"/>
</a>

<br><br>

<a href="https://github.com/hyemin22/REPO_NAME_3">
  <img width="48%" src="https://github-readme-stats.vercel.app/api/pin/?username=hyemin22&repo=REPO_NAME_3&theme=transparent&hide_border=false"/>
</a>

</div>

<br>

### 🩵 Eyes On U

**AIoT 기반 실종자 탐색 관제 시스템**

`Backend` · `Database` · `Infrastructure`

<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square"/>
<img src="https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white"/>
<img src="https://img.shields.io/badge/WebSocket-010101?style=flat-square"/>

CCTV, AI 서버, Backend, 관제 시스템이 연결되는 환경에서
**데이터 흐름과 시스템 간 API 구조를 설계했습니다.**

* 실종 사건 · CCTV · 탐색 조건 · 후보 · 분석 작업 등 주요 도메인 설계
* 현장 이벤트를 그대로 저장하지 않고 인증된 장치인지, 탐색 대상 CCTV인지 등을 검증한 뒤 후보 데이터로 관리
* 재전송 및 동시 요청 상황에서도 데이터가 어긋나지 않도록 **멱등성·동시성 고려**
* 사건별 분석 작업을 각각 조회하던 구조에서 반복 API 요청 문제 발견
* 여러 사건 ID를 한 번에 조회하는 **Bulk API로 개선**
* 사건 10건 조회 기준 API 요청 **10회 → 1회**
* Backend ↔ AI 간 API 해석 차이를 줄이기 위해 **요청·응답 규격 및 테스트 기준 문서화**

<br>

---

### 💜 기억담아

**가족의 일상과 추억을 기록하고 공유하는 커뮤니티 서비스**

`Backend Lead` · `Android` · `Planning`

<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white"/>
<img src="https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white"/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS%20EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white"/>
<img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white"/>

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

<br>

---

### 💚 SnapEat

**사진 기반 식사 기록 및 AI 영양 분석 서비스**

`Frontend`

<img src="https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white"/>
<img src="https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white"/>
<img src="https://img.shields.io/badge/MSW-FF6A33?style=flat-square"/>

* Vue 3 기반 화면 구현 및 Backend API 연동
* 대량 데이터 조회를 위한 **Cursor Pagination** 적용
* 일시적인 서버 장애 상황을 고려해 **502 Retry 정책** 적용
* Vitest · MSW 기반 테스트 환경 구성
* 서버에서 관리되는 데이터와 사용자 선택값을 분리해 상태 관리
* 로딩 · 오류 · 빈 데이터 등 API 상태에 따른 UI 처리

<br>

## ✦ What I Focus On

<div align="center">

<img src="https://img.shields.io/badge/Data%20Integrity-EEF2FF?style=for-the-badge&logoColor=6366F1"/>
<img src="https://img.shields.io/badge/API%20Design-EDE9FE?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Transaction-ECFDF5?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Maintainability-DBEAFE?style=for-the-badge"/>

</div>

<br>

* **Data Integrity** — 데이터의 관계와 변경 책임을 명확하게 설계합니다.
* **API Design** — 시스템 간 계약과 데이터 흐름을 명확하게 정의합니다.
* **Transaction** — 여러 변경 작업이 안전하게 처리되는 경계를 고민합니다.
* **Maintainability** — 기능 구현 이후의 운영과 확장까지 고려합니다.

<br>

## ✦ Tech Stack

### Backend

<p>
<img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white"/>
<img src="https://img.shields.io/badge/JPA%20%2F%20Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white"/>
</p>

### Database & Infra

<p>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/AWS%20EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white"/>
<img src="https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white"/>
</p>

### Frontend & Mobile

<p>
<img src="https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white"/>
</p>

### Collaboration

<p>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
<img src="https://img.shields.io/badge/GitLab-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white"/>
<img src="https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white"/>
</p>

<br>

## ✦ Experience & Awards

|         Period        | Experience                                    |
| :-------------------: | --------------------------------------------- |
|     **2026.01 —**     | Samsung Software·AI Academy For Youth **15기** |
| **2025.09 — 2025.10** | **Toss Vision Assistant**                     |
|      **2024.11**      | 🏆 한국멀티미디어학회 **Best Paper Award**             |
|      **2024.12**      | 📄 Software Copyright **C-2024-055425**       |

<br>

## ✦ Education

🎓 **서울여자대학교**

* 디지털미디어학과
* 소프트웨어융합학과 복수전공

<br>

## ✦ Certification

<div align="center">

<img src="https://img.shields.io/badge/정보처리기사-6366F1?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SQLD-8B5CF6?style=for-the-badge"/>
<img src="https://img.shields.io/badge/ADsP-10B981?style=for-the-badge"/>
<img src="https://img.shields.io/badge/TOEIC%20Speaking-AL-3B82F6?style=for-the-badge"/>

</div>

<br>

## ✦ GitHub Stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=hyemin22&show_icons=true&hide_border=true"/>

<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=hyemin22&layout=compact&hide_border=true"/>

</div>

<br>

<div align="center">

### Build reliable systems from reliable data.

데이터가 올바르게 흐르는 구조를 고민하고,
사용자가 신뢰할 수 있는 서비스를 만들겠습니다.

</div>
