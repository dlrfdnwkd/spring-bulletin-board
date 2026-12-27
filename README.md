<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.svg">
  <img src="docs/images/banner-light.svg" alt="스프링 게시판. 가입, 로그인, 내 정보까지 만든 회원 기능. Java · Spring MVC · MySQL · jQuery" width="100%">
</picture>

# 스프링 게시판 (회원 기능)

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring](https://img.shields.io/badge/Spring-6DB33F?style=flat-square&logo=spring&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=flat-square&logo=jquery&logoColor=white)

스프링 MVC와 JSP로 만드는 게시판입니다. 2021년에 시작했고 **지금은 회원 기능까지** 있습니다. 글쓰기와 목록은 아직 없습니다.

## 지금 되는 것
- 회원 가입, 아이디와 이메일 중복 확인
- 로그인, 로그아웃(세션)
- 내 정보 보기, 수정, 탈퇴

## 구조

| 위치 (`bulletinBoard/src/main`) | 하는 일 |
|---|---|
| `java/.../controller` | 화면 이동 `ViewController`, 회원 `UserController`, 로그인 `SessionController` |
| `java/.../service`, `dao`, `model` | 업무 규칙, DB 코드, 데이터 |
| `webapp/WEB-INF/views` | JSP 화면(로그인, 가입, 메인, 내 정보) |

## 실행하려면
- Java 8, Maven, 톰캣 같은 서블릿 컨테이너, MySQL이 필요합니다.
- `webapp/WEB-INF/config/jdbc.properties`의 접속 주소와 사용자를 자신의 환경에 맞게 바꿉니다.
- DB 비밀번호는 파일에 적지 않고 환경 변수 `DB_PASSWORD`로 넣습니다. 톰캣(또는 이클립스)을 켜기 전에 설정해야 하고, 없으면 앱이 시작되지 않습니다.
- 테이블을 만드는 SQL은 저장소에 없습니다. `UserDAO.java`의 쿼리를 참고합니다.

## 라이선스
[Apache-2.0](LICENSE)
