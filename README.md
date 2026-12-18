<h1 align="center">Java · Spring Boot Backend Developer</h1>

<p align="center">
  <b>회원 기능 개발부터 팀 코드 통합, EC2 수동 배포까지 경험했습니다.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&amp;logo=openjdk&amp;logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/Spring%20Security-4D8F2A?style=for-the-badge&amp;logo=springsecurity&amp;logoColor=white" alt="Spring Security">
  <img src="https://img.shields.io/badge/JPA-59666C?style=for-the-badge&amp;logo=hibernate&amp;logoColor=white" alt="JPA">
</p>

여러 팀 프로젝트에서 팀장을 맡아 역할 분담과 코드 통합을 이끌었으며, 회원가입·로그인·마이페이지 등 회원 기능을 구현했습니다. 기능 구현에 그치지 않고 중복 저장 방지와 접근 권한 등 예외 상황을 보완하고, AWS EC2에서 Docker를 이용한 수동 배포까지 진행했습니다.

진행한 프로젝트와 기술별 실습 코드를 아래에 정리했습니다.

<p align="center">
  <a href="#대표-프로젝트"><img src="https://img.shields.io/badge/Projects-245BFF?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Projects"></a>
  <a href="https://github.com/CBY000724/coding-practice"><img src="https://img.shields.io/badge/Practice-7C3AED?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Practice"></a>
  <a href="https://app.notion.com/p/432e8286712581369567f42b06e31efe"><img src="https://img.shields.io/badge/Study%20Notes-212121?style=for-the-badge&amp;logo=notion&amp;logoColor=white" alt="Study Notes"></a>
</p>

---

## 대표 프로젝트

### 01. 동네 빌림 | 물품 공유·대여 서비스

필요한 물품을 일정 기간 빌리고, 사용 빈도가 낮은 물품을 공유하는 웹 서비스입니다.  
팀 전체가 회원 관리, 물품 등록·검색, 대여 신청·관리, 후기·찜·결제 기능을 나누어 구현했습니다.

<table>
  <tr>
    <td width="50%"><img src="./assets/projects/share-main.png" alt="동네 빌림 메인 화면: 물품 검색과 카테고리, 새로 등록된 물품" width="100%"></td>
    <td width="50%"><img src="./assets/projects/share-mypage.png" alt="동네 빌림 마이페이지: 내가 등록한 물품과 관리 메뉴" width="100%"></td>
  </tr>
  <tr><td align="center">메인 · 물품 검색과 목록</td><td align="center">마이페이지 · 등록 물품 관리</td></tr>
</table>

**담당 업무**  
팀장으로 회원가입·로그인·로그아웃, 회원정보·비밀번호·프로필 관리, 관리자 회원 관리와 GitHub 병합을 담당했습니다.

| 구현한 내용 | 고려한 점과 처리 방법 |
| --- | --- |
| 아이디 중복 저장 방지 | 화면의 중복 확인 이후에도 같은 아이디로 가입할 수 있으므로, 가입 요청에서 다시 검사하고 DB의 UNIQUE 제약으로 중복 저장을 차단했습니다. 저장 오류는 가입 화면에 안내했습니다. |
| 비밀번호 재확인 | 비밀번호 변경 전 현재 비밀번호를 확인하고, 확인 기록에 5분의 유효 시간을 적용했습니다. 시간이 지나면 다시 확인하도록 처리했습니다. |
| 주소 검색과 입력 검사 | 카카오 주소 검색으로 우편번호·도로명주소를 자동 입력했습니다. 시연 대상 지역인 부평동 주소인지 화면과 서버에서 각각 검사했습니다. |
| 팀 코드 통합 | 기능별 브랜치의 변경 사항을 develop에 먼저 병합하고, 연결되는 화면과 기능을 확인했습니다. |
| AWS EC2 수동 배포 | EC2의 Ubuntu 환경에서 Docker 이미지를 빌드하고 컨테이너를 실행했습니다. 포트 연결과 보안 그룹을 설정하고 로그·HTTP 응답으로 실행 상태를 확인했습니다. |

**사용 기술** · Java, Spring Boot, Spring Security, Spring Data JPA, Thymeleaf, H2  
**배포 경험** · Render 배포, AWS EC2 Ubuntu 환경에서 Docker 수동 배포

시연은 H2 메모리 DB를 사용해 앱 재시작 시 변경 데이터가 초기화됩니다. 데이터 영구 보관·HTTPS·자동 복구·CI/CD 자동 배포는 향후 개선 과제입니다.

[프로젝트 코드](https://github.com/CBY000724/share-platform/tree/develop/project) · [회원 기능 코드](https://github.com/CBY000724/share-platform/tree/develop/project/src/main/java/com/example/project/member) · [Render 시연 사이트](https://share-platform-q2z0.onrender.com)

### 02. 동네소식 | 동네 행사 SNS

동네 행사·캠퍼스 축제·팝업 소식을 검색하고 홍보하는 웹 서비스입니다.  
팀 전체가 행사 등록·검색·상세 조회와 좋아요·댓글을 구현했습니다.

<table>
  <tr>
    <td width="50%"><img src="./assets/projects/event-list.png" alt="동네소식 행사 목록: 검색과 분류, 행사 일정" width="100%"></td>
    <td width="50%"><img src="./assets/projects/event-detail.png" alt="동네소식 행사 상세: 행사 정보와 좋아요, 댓글" width="100%"></td>
  </tr>
  <tr><td align="center">행사 목록 · 검색과 분류</td><td align="center">행사 상세 · 정보와 좋아요·댓글</td></tr>
</table>

- **담당 업무** · 팀장, GitHub 관리, 회원가입·로그인·로그아웃, Render 배포
- **비밀번호 관리** · bcrypt로 비밀번호를 해시한 뒤 저장하고, 로그인할 때 입력값과 비교했습니다.
- **로그인 처리** · 로그인 성공 시 JWT를 쿠키로 발급해 이후 요청에서 로그인 여부를 확인했습니다.
- **사용 기술** · Node.js, Express, SQLite, EJS, bcrypt, JWT

[프로젝트 코드와 실행 방법](https://github.com/CBY000724/town_event_project3)

### 03. 계정 정보 관리 | Django 웹 애플리케이션

서비스별 사용자 이름·이메일·메모를 등록하고 조회·수정·삭제하는 프로젝트입니다.  
화면 입력부터 SQL 실행, 조회 결과 표시까지 이어지는 기본 흐름을 구현했습니다.

<p>
  <img src="./assets/projects/account-list.png" alt="계정 정보 관리 목록: 예시 데이터 8건과 상세·수정·삭제 메뉴" width="100%">
</p>

계정 목록 · 등록 정보 확인과 상세·수정·삭제

- **데이터 처리** · Django 뷰에서 MySQL에 SQL을 실행하고, 사용자 입력은 쿼리 매개변수로 전달했습니다.
- **요청 처리** · 등록·수정·삭제는 POST 요청으로 처리한 뒤 목록으로 이동하도록 구성했습니다.
- **확인 자료** · 테이블 정의 SQL, 예시 데이터 SQL, 실행 영상
- **사용 기술** · Python, Django, MySQL, HTML, CSS

[프로젝트 코드](https://github.com/CBY000724/account-management-project)

## 사용 기술과 학습 범위

### Backend

<p>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&amp;logo=openjdk&amp;logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/Spring%20Security-4D8F2A?style=for-the-badge&amp;logo=springsecurity&amp;logoColor=white" alt="Spring Security">
  <img src="https://img.shields.io/badge/JPA-59666C?style=for-the-badge&amp;logo=hibernate&amp;logoColor=white" alt="JPA">
  <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&amp;logo=nodedotjs&amp;logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Express-333333?style=for-the-badge&amp;logo=express&amp;logoColor=white" alt="Express">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&amp;logo=django&amp;logoColor=white" alt="Django">
</p>

### Database & View

<p>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&amp;logo=mysql&amp;logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&amp;logo=sqlite&amp;logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/H2-20518E?style=for-the-badge" alt="H2">
  <img src="https://img.shields.io/badge/Thymeleaf-005F0F?style=for-the-badge&amp;logo=thymeleaf&amp;logoColor=white" alt="Thymeleaf">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&amp;logo=html5&amp;logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&amp;logo=javascript&amp;logoColor=black" alt="JavaScript">
</p>

### Deployment & Collaboration

<p>
  <img src="https://img.shields.io/badge/AWS%20EC2-FF9900?style=for-the-badge" alt="AWS EC2">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&amp;logo=docker&amp;logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&amp;logo=ubuntu&amp;logoColor=white" alt="Ubuntu">
  <img src="https://img.shields.io/badge/Render-222222?style=for-the-badge&amp;logo=render&amp;logoColor=white" alt="Render">
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&amp;logo=git&amp;logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub">
</p>


| 구분 | 프로젝트에서 사용한 내용 |
| --- | --- |
| Java · Spring Boot | 회원 기능, 요청·응답 처리, Service 검증, JPA 저장·조회 |
| 인증 · 접근 제어 | Spring Security 세션 로그인, BCrypt, Node.js JWT 쿠키 |
| DB | H2·MySQL·SQLite, SQL CRUD, 테이블 관계, 중복 방지 제약 |
| 화면 | Thymeleaf·EJS·Django Templates, HTML·CSS·JavaScript |
| 협업 · 배포 | GitHub 브랜치·PR·병합, Render 배포, EC2에서 Docker 수동 배포 |

React의 상태·이벤트·라우팅, TanStack Query, Zustand와 QueryDSL 등은 **교육 실습으로 학습한 내용**입니다.  
프로젝트에 적용한 기술과 실습한 기술을 구분해 정리했습니다.

[기술별 실습 코드와 세부 학습 내용 보기 →](https://github.com/CBY000724/coding-practice)
