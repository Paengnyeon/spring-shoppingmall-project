# Spring B | 가구 쇼핑몰

2021.09 ~ 2021.10 / 팀 프로젝트 / 회원가입과 로그인 화면 담당

[회원가입 화면](B/src/main/webapp/WEB-INF/views/join.jsp)에서 입력값을 검사하고 서버 응답에 따라 가입 결과를 표시했습니다. [로그인 화면](B/src/main/webapp/WEB-INF/views/login.jsp)과 세션을 이용한 인증 처리에도 참여했습니다.

![로그인 화면](assets/img/me01.gif)

## 가입 요청과 화면 이동을 분리한 이유

가입 버튼을 누르자마자 양식이 제출되면, 서버가 아이디 중복을 알려 줘도 사용자가 같은 화면에서 값을 고치기 어렵습니다. 버튼을 `type="button"`으로 두고 `signUpValidation()`에서 입력값을 먼저 검사했습니다.

검사를 통과하면 jQuery로 폼 데이터를 묶어 `POST /join.do`로 보냅니다. [LoginController](B/src/main/java/com/B/controller/LoginController.java)에서 아이디를 확인한 뒤 반환한 값에 따라 화면을 나눴습니다.

| 응답 | 화면 동작 |
| --- | --- |
| `1` 중복 | 가입 화면에 남아 아이디 입력란에 오류 표시 |
| `0` 가입 완료 | 안내 메시지를 표시한 뒤 로그인 화면으로 이동 |

현재 코드는 아이디 중복과 가입 완료만 구분합니다. 네트워크 오류로 응답을 받지 못했을 때 안내하는 처리는 이 Ajax 요청에 없습니다.

## 프로젝트 구성

사용자는 가구를 검색하고 장바구니에 담아 주문할 수 있습니다. 관리자는 상품, 주문, 고객 정보와 접속 기록을 관리합니다.

- 화면은 JSP, HTML, CSS, JavaScript, jQuery로 구현
- 서버는 Java, Spring MVC, MyBatis, Tomcat 사용
- 데이터베이스는 MariaDB 사용

[서비스 코드](B/src/main/java/com/B/serivce/LoginServiceImpl.java) · [데이터 접근 코드](B/src/main/java/com/B/dao/LoginDAO.java) · [회원 쿼리](B/src/main/resources/mapper/Login_SQL.xml)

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
