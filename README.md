# Spring B | 가구 쇼핑몰

**회원가입과 로그인 화면 개발** · 2021.09 ~ 2021.10 · 팀 프로젝트

[회원가입 입력 검사](B/src/main/webapp/WEB-INF/views/join.jsp#L180-L228) · [가입 결과 처리](B/src/main/webapp/WEB-INF/views/join.jsp#L231-L250) · [로그인 화면](B/src/main/webapp/WEB-INF/views/login.jsp#L33-L56)

회원가입 마지막 단계에서 아이디가 중복되면 이미 입력한 주소와 연락처는 그대로 두고 아이디만 고칠 수 있게 했습니다. 가입이 끝나면 로그인 화면으로 이동합니다.

![로그인 화면](assets/img/me01.gif)

## 가입 요청과 화면 이동을 분리한 이유

[회원가입 화면](B/src/main/webapp/WEB-INF/views/join.jsp)에서 빈칸이 있는지, 비밀번호를 두 번 같은 값으로 입력했는지 먼저 확인합니다. 아이디 중복 여부는 서버에서 확인해야 합니다. 이때 화면을 새로 열지 않도록 jQuery의 Ajax로 입력값을 보내고 [서버 응답](B/src/main/java/com/B/controller/LoginController.java#L100-L132)을 기다리게 했습니다.

| 요청 | 응답 | 화면에서 처리한 일 |
| --- | --- | --- |
| 회원가입 | `1` 아이디 중복 | 입력값을 유지하고 아이디 옆에 중복 안내 표시 |
| 회원가입 | `0` 가입 완료 | 완료 메시지를 띄운 뒤 로그인 화면으로 이동 |
| 로그인 | `2` 인증 실패 | 로그인 화면에 남아 아이디와 비밀번호 확인 안내 |
| 로그인 | `3` 인증 성공 | 쇼핑몰 메인 화면으로 이동 |

로그인에 성공하면 [서버](B/src/main/java/com/B/controller/LoginController.java#L47-L82)가 세션에 회원 정보를 저장합니다. [로그인 화면](B/src/main/webapp/WEB-INF/views/login.jsp)은 성공 응답을 받은 뒤에만 메인 화면으로 이동합니다.

**통신 오류 처리**에는 한계가 있습니다. 가입 요청에 응답이 오지 않으면 별도 안내가 없습니다. 로그인할 때는 통신이 끊겨도 아이디나 비밀번호가 틀렸다는 메시지가 나옵니다.

## 프로젝트 구성

회원가입과 로그인 화면은 JSP, HTML, CSS, JavaScript와 jQuery로 작성했습니다. 팀에서 함께 만든 쇼핑몰은 상품 검색, 장바구니, 주문과 결제를 지원합니다. 관리자는 상품, 주문, 회원과 접속 기록을 관리합니다.

[회원 컨트롤러](B/src/main/java/com/B/controller/LoginController.java) · [서비스](B/src/main/java/com/B/serivce/LoginServiceImpl.java) · [데이터 접근](B/src/main/java/com/B/dao/LoginDAO.java) · [회원 쿼리](B/src/main/resources/mapper/Login_SQL.xml)

## 실행 환경

[프로젝트 설정](B/pom.xml)은 Java 11, Maven, Spring MVC, MyBatis 기준입니다. MariaDB에 필요한 테이블을 만들고 DB 연결을 설정합니다. `B` 폴더를 Maven 웹 프로젝트로 불러와 Tomcat에 배포합니다. [첫 화면](B/src/main/webapp/WEB-INF/web.xml#L5-L7)은 `index.do`입니다.

## 팀 자료

<details>
<summary>팀 구성과 개발 일정</summary>

- 팀장 / 이현아
- 프론트엔드 / 강재하, 이윤지, 박진원
- 백엔드 / 정원우, 권오선

![개발 일정](assets/img/SpringB_개발일정.PNG)

</details>

<details>
<summary>주문, 검색, 관리자 화면</summary>

![가구 쇼핑몰 첫 화면](https://user-images.githubusercontent.com/84365905/139381112-ac3e0a00-97cc-40a6-8e65-65c11f9bce73.jpg)

![메인에서 장바구니와 결제까지](assets/img/me02.gif)
![주문, 고객, 접속 기록, 상품 관리](assets/img/me03.gif)
![최근 본 상품과 교환 신청](assets/img/me04.gif)
![재고별 상품 상세와 바로구매](assets/img/me05.gif)
![상품 검색](assets/img/Bg06.gif)

</details>

<details>
<summary>기술 구성과 데이터베이스 설계</summary>

![기술 구성](assets/img/img02.png)
![테이블 관계도](assets/img/SpringB%20ERD.png)

</details>

<details>
<summary>개발 당시 참고 자료</summary>

기존에 쓰고 있던 DB를 다른 DB로 옮기는 방법

![img](https://user-images.githubusercontent.com/84365905/139384362-4da8956c-4d1e-4535-b758-b69b54fb6a49.png)

채팅 위젯 tawk

![image](https://user-images.githubusercontent.com/84365905/139384743-99ed6605-4d89-4f55-8e7c-127b13edab53.png)

사진 클라우드 사이트 'Blogger'

![image](https://user-images.githubusercontent.com/84365905/139384984-ff743860-2f5f-48d0-9440-a534c24a65d9.png)

컬러 조합 사이트

![image](https://user-images.githubusercontent.com/84365905/139385655-71016def-5d07-4708-8e21-232adba39126.png)

</details>
