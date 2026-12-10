# 안녕하세요, 최병연입니다

Java와 Spring Boot를 중심으로 웹 백엔드를 공부하고 있습니다. Django로 계정 정보 관리 웹앱을 만들며 화면과 데이터베이스를 연결했고, 이후 Spring Boot로 물품 대여 서비스를, Node.js로 행사 홍보 SNS를 개발했습니다.

[대표 프로젝트](#대표-프로젝트) · [개발 실습 모음](https://github.com/CBY000724/coding-practice)

## 대표 프로젝트

### 동네 빌림 · 물품 공유·대여 플랫폼

이웃끼리 물품을 등록하고 대여를 신청할 수 있는 웹 서비스입니다. 물품 등록부터 대여 신청과 관리, 이용 후기까지 이어지는 흐름을 구현했습니다.

- **주요 기능** · 회원 관리, 물품 등록·조회, 대여 신청·관리, 후기 조회
- **코드 구조** · 회원·물품·대여·리뷰 기능별로 패키지를 나누고, Controller에서 요청을 받아 Service와 Repository로 연결합니다.
- **사용 기술** · Java, Spring Boot, Spring Data JPA, Spring Security, Thymeleaf, H2

[프로젝트 코드 보기](https://github.com/CBY000724/share-platform/tree/develop/project)

### 동네소식 · 동네 행사 SNS

동네 행사, 캠퍼스 축제, 팝업 소식을 검색하고 직접 홍보할 수 있는 모바일 웹 서비스입니다.

- **주요 기능** · 행사 검색·분류, 상세 조회, 회원가입·로그인, 행사 등록·수정·삭제, 좋아요·댓글
- **구현 포인트** · 로그인 시 JWT 쿠키를 발급하고, 행사 수정·삭제는 작성자만 할 수 있도록 구성했습니다. 행사와 좋아요·댓글의 관계를 SQLite에 정의했습니다.
- **사용 기술** · Node.js, Express, SQLite, EJS

[프로젝트 코드와 실행 방법 보기](https://github.com/CBY000724/town_event_project3)

### 계정 정보 관리 · 첫 번째 프로젝트

서비스별 사용자 이름, 이메일, 메모를 한곳에서 관리하는 웹 애플리케이션입니다.

- **주요 기능** · 계정 정보 등록, 목록·상세 조회, 수정·삭제
- **구현 포인트** · Django 뷰에서 파라미터를 전달해 MySQL 쿼리를 실행하고, 조회 결과를 템플릿에 표시했습니다. 저장소에 테이블 정의 SQL, 예시 데이터, 시연 영상을 함께 올렸습니다.
- **사용 기술** · Python, Django, MySQL, HTML, CSS

[프로젝트 코드와 시연 자료 보기](https://github.com/CBY000724/account-management-project)

## 개발 실습

| 분야 | 실습 내용 |
| --- | --- |
| [Java](https://github.com/CBY000724/coding-practice/tree/java) | 제어문, 배열, 상속·인터페이스, 예외 처리, 컬렉션 |
| [Spring](https://github.com/CBY000724/coding-practice/tree/spring/spring-projects) | 고객·주문 JPA CRUD, REST 댓글 게시판, QueryDSL, Thymeleaf |
| [MySQL](https://github.com/CBY000724/coding-practice/tree/mysql/mysql) | 조회 조건, 집계, 조인, 데이터 변경 |
| [Python · Django](https://github.com/CBY000724/coding-practice/tree/python-django) | Python 기초, Django 라우팅과 템플릿 |
| [Node.js](https://github.com/CBY000724/coding-practice/tree/nodejs/node) | Express 라우팅, CRUD, EJS, JWT 인증 |
| [React](https://github.com/CBY000724/coding-practice/tree/react/react) | 상태와 이벤트, 라우팅, TanStack Query, Zustand |
| [웹 기초](https://github.com/CBY000724/coding-practice/tree/web-basics) | HTML, CSS, JavaScript |
