# 테스트 용 DB 사용 이유
https://ybe-teamcook7.hashnode.dev/spring-boot-test-test-db
https://velog.io/@minnseong/spring-db-test

# 테스트 DB 설정 방법 (H2)
- 여기 프로젝트 기준으로 설명합니다
- Intelij 기준 설정 방법입니다

### 1.
![image](https://github.com/user-attachments/assets/7a651112-5eb9-4d56-8231-ac12bce0ba34)   
`test/resources/application.properties`

### 2.
![image](https://github.com/user-attachments/assets/5f519193-bd43-443e-bf34-7c00ecce1bd3)   
화살표가 가리키는 아이콘 클릭

### 3.
![image](https://github.com/user-attachments/assets/506ca5aa-3295-4fd9-a635-c7fee4ed6319)   
H2 드라이버가 있는 지 확인.
없다면 설치하는 버튼이 아마 있을 것입니다.

### 4. 
![image](https://github.com/user-attachments/assets/697db5c0-e774-4f12-9ddf-c50253db1c7d)   
`Authentication` 에서 `No Auth` 선택

### 5.
![image](https://github.com/user-attachments/assets/93d0349c-1908-4b27-b5cc-cd4a48e29d4d)   
Test Connection 버튼을 눌렀을 때 사진과 같이 뜬다면 성공적으로 설정이 완료되었습니다.

