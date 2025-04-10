# Spring Security 로그인 테스트 하는 방법

작성일: 2025. 4. 10

---

- 리포지터리: backend
- 브랜치: feature/signin
- 커밋 날짜: 2025. 5. 9.
- 커밋 메세지: **feat: 로그인 기능 구현**
- 커밋 ID: 1ef74f92391d7e33aa9ff48874b484c33608f12d

---

## 1. 사전 준비

1. 테스트용 mysql 데이터베이스 서버 만들고 실행하기

> mysql 설치 후 계정 만들고 **moanote**라는 이름의 데이터베이스 만들고 실행
> 
> 
> 어캐 하는지 모르겠다면 구글에 검색해보면 아주 잘 나옴
> 
1. application.properties에 데이터 베이스 연결하기

```bash
# 백엔드 앱 기본 설정
spring.application.name=backend
server.port=8080

# 데이터베이스 연결 설정
spring.datasource.url=jdbc:mysql://localhost:3306/moanote
spring.datasource.username=[데이터 베이스 서버 ID]
spring.datasource.password=[데이터 베이스 서버 비밀번호]
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# JPA 설정
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
spring.jpa.show-sql=true
```

1. pom.xml에 JPA, Spring Security, thymleaf 의존성 설치하기

```xml
  
<!-- <dependencies></dependecies> 태그 안에 작성 -->
<!-- 이미 있으면 작성할 필요 없음 -->

<!-- JPA -->
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>

<!-- MySQL -->
<dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <version>8.0.33</version>
</dependency>
		
<!-- thymeleaf -->
<dependency>
    	<groupId>org.springframework.boot</groupId>
    	<artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```

1. 빌드

```bash
# 의존성 설치
./mvnw install

# 스프링 부트 빌드
# 성공적으로 빌드되면 localhost:8080의 서버가 실행되고 데이터베이스 테이블도 자동으로 만들어 짐
./mvnw spring-boot:run
```

## 2. 테스트 용 사용자 계정 생성

1. 비밀번호 암호화
- EncodingTest.java 파일에 보면 “1234”가 입력된 함수가 보일 것임
- 이 함수가 입력한 값을 BCrypt로 암호화 해주는 함수
- 원하는 비밀번호를 샘플과 같이 입력하고 실행하면 콘솔에 해시 값이 뜰 것임
- 이 값을 복사한다.

```bash
# 예시("1234"를 함수에 줬을 때)
# 실행할 때 마다 다른 값이 나오지만 모두 같은 "1234"로 인식함
$2a$10$ugdhA7sE.6yweCjPFPNwWOJo/q3y/D1JkYkN6nosR2jHZqUnowXjC
```

1. 데이터베이스에 테스트 용 사용자 계정 만들기
- mysql 터미널에 아래의 쿼리문을 실행한다.

```sql
# 모아노트 데이터 베이스에 진입
USE moanote;

# id에 1, username에 'testuser', password에 해시 값을 집어넣는다.
INSERT INTO user (id, username, password) VALUES (1, 'testuser', '복사한 해시 값');

# 아래 명령어 실행시 입력한 값이 표로 표시된다면 성공
SELECT * FROM user;
```

## 3. 로그인 테스트

1. 로컬 호스트 8080번 포트로 실행되는 서버를 브라우저로 연다.

```bash
# 주소창에 입력
http://localhost:8080
```

1. 로그인 창에 ID와 비밀번호를 입력한다.

> 아이디: testuser
> 
> 
> 비밀번호: 1234
> 
1. `http://localhost:8080/home`으로 리다이렉트 되며 **환영합니다**라는 문구가 뜨면 성공
2. `http://localhost:8080/login?error`로 리다이렉트 되며 밑에 빨간 글씨가 뜨면 실패

## 4. 개발자 도구로 확인

1. 브라우저 개발자 도구를 연다(단축키: ctrl + shift + I)
2. Network 버튼 클릭
3. 로그인 성공 시 home에서 JSESSIONID라는 이름의 쿠키가 생성되었다면 성공

```bash
# 예시
cookie: JSESSIONID=9F4ED9EF2A259C3FA832461559866F06
```

> **JSESSIONID란?**
> 
> 
> Spring Security에서 사용자 인증을 위해 사용하는 값으로 쿠키 형태로 저장됨
>