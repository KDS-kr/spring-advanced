# Spring Advanced

 
## 프로젝트 소개

Spring Boot 기반 일정 관리 프로젝트의 기존 코드를 분석하고,
오류 해결, 인증 기능 복구, 코드 리팩토링, 연관관계 조회 개선,
단위 테스트 수정을 진행한 개인 과제입니다.

## 기술 스택

- Java 17
- Spring Boot 3.3.3
- Spring Data JPA
- MySQL
- Gradle
- JWT, BCrypt
- JUnit 5, Mockito
- Postman

## 과제 진행 현황

| Level | 구현 내용 | 완료 여부 |
|---|---|---|
| Lv.0 | 프로젝트 실행 오류 분석 및 해결 | 완료 |
| Lv.1 | ArgumentResolver 등록 | 완료 |
| Lv.2 | Early Return 및 Validation | 완료 |
| Lv.3 | EntityGraph 적용 | 완료 |
| Lv.4 | 테스트 코드 및 서비스 로직 개선 | 완료 |
| Lv.5 | Interceptor 및 AOP 로깅 | 미진행 |
| Lv.6 | 추가 문제 정의 및 해결 | 미진행 |
| Lv.7 | 테스트 커버리지 측정 | 미진행 |

## 주요 구현 내용

### Lv.0 프로젝트 초기 설정

- 누락된 Gradle Wrapper 설정 파일 복구
- application.properties 설정
- MySQL 데이터베이스 생성 및 연결
- JWT 비밀키와 DB 비밀번호 환경 변수 관리
- Spring Boot 서버 정상 실행 확인

### Lv.1 ArgumentResolver

- WebConfig 클래스 생성
- WebMvcConfigurer 구현
- AuthUserArgumentResolver 등록
- 회원가입, 로그인 및 JWT 인증을 통한 일정 생성 확인

### Lv.2 코드 개선

- AuthService의 이메일 중복 검사 순서 변경
- 불필요한 비밀번호 해시 연산 방지
- WeatherClient의 불필요한 else 제거
- 비밀번호 형식 검증을 Service에서 요청 DTO로 이동
- @NotBlank, @Size, @Pattern, @Valid 적용

### Lv.3 EntityGraph

- 기존 JPQL FETCH JOIN을 @EntityGraph 방식으로 변경
- 목록 및 단건 일정 조회 시 연관 사용자 정보 함께 조회
- Postman 응답 및 Hibernate JOIN SQL 확인

### Lv.4 테스트 코드 개선

- PasswordEncoderTest 매개변수 순서 수정
- CommentServiceTest 기대 예외 타입 수정
- ManagerServiceTest 기대 예외 메시지 및 메서드명 수정
- ManagerService의 null 검사 추가
- Given-When-Then 구조를 활용한 테스트 검증

## 트러블슈팅

| 문제 | 원인 | 해결 방법 |
|---|---|---|
| Gradle 실행 실패 | Wrapper 설정 파일 누락 | gradle-wrapper.properties 복구 |
| 서버 실행 실패 | DataSource 연결 설정 누락 | MySQL 및 application.properties 설정 |
| 인증 정보 전달 문제 | ArgumentResolver 등록 누락 | WebConfig에서 Resolver 등록 |
| 불필요한 해시 연산 | 이메일 중복 검사 순서 문제 | 중복 검사 우선 실행 |
| 비밀번호 형식 검증 | Service에 입력 형식 검증이 포함됨 | DTO Validation 적용 |
| 비밀번호 테스트 실패 | matches 매개변수 순서 오류 | 원본 비밀번호와 해시값 순서 수정 |
| 예외 테스트 실패 | 기대 예외 타입 및 메시지 불일치 | 실제 요구사항에 맞게 테스트 수정 |
| NullPointerException | User 객체의 null 검사 누락 | null 검사 및 단축 평가 적용 |

## 실행 방법

MySQL에 spring_advanced 데이터베이스를 생성하고
프로젝트에서 사용하는 JWT_SECRET_KEY, DB_PASSWORD 환경 변수를 설정합니다.

Windows 환경에서 서버 실행:

`.\gradlew.bat bootRun`

전체 테스트 실행:

`.\gradlew.bat test`

## 테스트 결과

- PasswordEncoderTest 통과
- CommentServiceTest 통과
- ManagerServiceTest 통과
- 전체 Gradle 테스트 실행 성공 (BUILD SUCCESSFUL)

## 프로젝트 회고

기능을 구현하는 것뿐만 아니라 코드의 가독성과 책임 분리,
연관 엔티티 조회 방식, 예외 상황에 대한 테스트가 중요하다는 것을 배웠습니다.

특히 오류가 발생했을 때 테스트 코드의 문제인지 실제 서비스 로직의 문제인지
구분하고 원인을 분석하는 경험을 할 수 있었습니다.

향후 Interceptor와 AOP를 활용한 API 로깅 및
테스트 커버리지 측정을 추가로 학습할 계획입니다.
