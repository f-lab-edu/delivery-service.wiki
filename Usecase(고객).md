# DB 스키마  
![User_Base](https://user-images.githubusercontent.com/30804139/71701740-b9368800-2e0e-11ea-8b32-895dd462ed1e.png)  
![ERD_User_Base](https://user-images.githubusercontent.com/30804139/71701741-bb004b80-2e0e-11ea-9955-2ee1c28e4784.png)  
![스크린샷 2020-01-03 오전 11 34 58](https://user-images.githubusercontent.com/30804139/71704343-1fc2a280-2e1d-11ea-9316-e0201c4441c5.png)![스크린샷 2020-01-03 오전 11 35 05](https://user-images.githubusercontent.com/30804139/71704342-1e917580-2e1d-11ea-8fa2-4351c1f1a726.png)


# 요구기능
## 로그인 및 회원정보 관련  
![메인화면](https://user-images.githubusercontent.com/30804139/71703097-56e18580-2e16-11ea-99eb-c572d3e85e96.png)![고객-회원가입](https://user-images.githubusercontent.com/30804139/71703150-94461300-2e16-11ea-8333-ffce35091ed7.png)  
1. 고객 정보를 저장하기 위한 회원가입 기능 필요
    - 필수정보 : 아이디, 비밀번호, 이름, 휴대폰번호, 생년월일  
2. 고객을 식별하기 위해 아이디 중복확인 체크 기능 필요
    - 아이디 중복 시 상태코드 CONFLICT(409) 에러 발생  
3. 저장된 고객 정보가 맞는지 확인하기 위해 로그인 기능 필요
    - 고객이 입력한 ID, PW 값이 DB에 저장되어 있는지 확인
    - 고객이 존재할 시 Session에 사용자 ID값 저장
4. 일정 기간 이후 고객 비밀번호를 변경하기 위한 기능 필요
5. 고객이 서비스에서 탈퇴하기 위한 회원탈퇴 기능 필요
    - DB의 상태(Status) 값을 Delete로 변경
6. 고객이 입력한 정보를 수정하기 위한 회원정보 변경 기능 필요
7. 고객이 입력한 정보를 확인하기 위한 회원정보 조회 기능 필요

## 배달 주문관련
![고객-지도검색](https://user-images.githubusercontent.com/30804139/71703900-a629b500-2e1a-11ea-9b50-d48877126328.png)
![고객-상품등록](https://user-images.githubusercontent.com/30804139/71703901-a6c24b80-2e1a-11ea-82ac-4782eac101ea.png)
![고객-결제](https://user-images.githubusercontent.com/30804139/71703902-a6c24b80-2e1a-11ea-800e-1f9b167bf4cf.png)
![고객-주문리스트](https://user-images.githubusercontent.com/30804139/71703904-a6c24b80-2e1a-11ea-8c9a-14ccf8844198.png)
![고객-주문세부정보](https://user-images.githubusercontent.com/30804139/71703905-a75ae200-2e1a-11ea-90b2-59ac4f9c64b8.png)  
1. 배달주문을 하기 위한 출발지와 도착지 정보 필요  
2. 배달 상품 정보를 입력하기 위한 기능 필요
     - 필수정보 : 매장명, 배달 물품, 추가 정보  
3. 배달 물품 신청완료하기 위한 결제 기능 필요  
4. 고객이 주문한 리스트를 확인하기 기능 필요
     - 제공하는 정보 : 출발지, 도착지, 배달종류, 배달원, 배달상태  
5. 고객이 주문한 물품에 관한 세부정보를 확인하기 위한 기능 필요



