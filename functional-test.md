# functional test
[1. 회원가입](#1-회원가입)

[2. 로그인](#2-로그인)

[3. 계좌 생성](#3-계좌-생성)

[4. 입금](#4-입금)

[5. 출금](#5-출금)

[6. 입금 내역 조회](#6-입금-내역-조회)

[7. 출금 내역 조회](#7-출금-내역-조회)

---
## 1. 회원가입
1) /users 로 POST 요청을 보냄

body에 회원 정보 입력

<img src="https://user-images.githubusercontent.com/51621520/141490226-ed4d0155-fc60-42ea-ab1c-7c62cacc125b.png" width=60% />


2-1) 회원가입 성공

<img src="https://user-images.githubusercontent.com/51621520/141490300-6c12a677-027e-4dd5-9c23-d4fb04fc810e.png" width=60% />


2-2) 회원가입 실패(아이디 중복)

<img src="https://user-images.githubusercontent.com/51621520/141490369-a68e56a1-6993-4098-bdf8-a2ba1e4d2f62.png" width=60% />


## 2. 로그인
1) /users/signin 으로 POST 요청 보냄

body에 로그인 정보 입력

<img src="https://user-images.githubusercontent.com/51621520/141490495-56129b7c-2aef-4ce3-b2db-a859939cbb7d.png" width=60% />


2-1) 로그인 성공

<img src="https://user-images.githubusercontent.com/51621520/141490549-071941bc-3447-4e80-8dbe-53b4d3cb0da0.png" width=60% />


2-2) 로그인 실패(일치하지 않는 비밀번호)

<img src="https://user-images.githubusercontent.com/51621520/141490665-572dabcb-6bca-4cb8-9b67-727712f36cd7.png" width=60% />


## 3. 계좌 생성
1) 로그인

body에 로그인 정보 입력

<img src="https://user-images.githubusercontent.com/51621520/141490738-71ff6cd2-b8e3-4df7-98ce-d9dd987ccd5b.png" width=60% />


2) 계좌 생성

로그인 때 받은 토큰을 헤더에 입력

<img src="https://user-images.githubusercontent.com/51621520/141491022-7388d414-6a8c-47fb-97ed-9d05337fa0fc.png" width=60% />

body에 계좌 번호 입력

<img src="https://user-images.githubusercontent.com/51621520/141490883-841c5721-de3a-4500-8c52-cbd3f06b54ce.png" width=60% />


3-1) 계좌 생성 성공

<img src="https://user-images.githubusercontent.com/51621520/141491249-8c2da31d-9b21-44dc-9857-6b7e0b63ac56.png" width=60% />


3-2) 계좌 생성 실패(계좌 번호 중복)

<img src="https://user-images.githubusercontent.com/51621520/141491336-b191e801-71b3-4408-abac-04d9be1bd151.png" width=60% />


## 4. 입금
1) 로그인

body에 로그인 정보 입력

<img src="https://user-images.githubusercontent.com/51621520/141490738-71ff6cd2-b8e3-4df7-98ce-d9dd987ccd5b.png" width=60% />


2) 입금
로그인 때 받은 토큰을 헤더에 입력

<img src="https://user-images.githubusercontent.com/51621520/141491697-968f4316-7952-4c9e-9cc5-87c1fae35e6c.png" width=60% />

body에 계좌 번호, 입금할 금액, 적요를 입력

<img src="https://user-images.githubusercontent.com/51621520/141491964-8448008a-a019-4ab4-87f7-e8f8e1b6fbb1.png" width=60% />


3-1) 입금 성공
response로 다음과 같은 메시지가 출력됨

<img src="https://user-images.githubusercontent.com/51621520/141492115-019c2280-48ab-43f8-a591-abfeaa19597e.png" width=60% />


3-2) 입금 실패(존재하지 않는 계좌 번호)

<img src="https://user-images.githubusercontent.com/51621520/141492256-fc92056b-c880-4816-bdc4-469b17ae922e.png" width=60% />


3-3) 입금 실패(계좌 번호 미입력시)

<img src="https://user-images.githubusercontent.com/51621520/141492716-dc08074f-6fbe-405d-ad77-c4afe811e4f2.png" width=60% />


3-4) 입금 실패(입금 금액 미입력시)

<img src="https://user-images.githubusercontent.com/51621520/141492597-2ec27dab-6bc2-4c5a-a764-cea1b83f115f.png" width=60% />


3-5) 입금 실패(적요 미입력시)

<img src="https://user-images.githubusercontent.com/51621520/141492842-e64de5ad-287b-4102-bf64-92a5251e0d32.png" width=60% />


3-6) 입금 실패(계좌의 소유주가 아닌 경우)

<img src="https://user-images.githubusercontent.com/51621520/141494099-9eb5d732-9c23-46de-a169-b8e69ab3cff9.png" width=60% />


## 5. 출금
1) 로그인
body에 로그인 정보 입력

<img src="https://user-images.githubusercontent.com/51621520/141490738-71ff6cd2-b8e3-4df7-98ce-d9dd987ccd5b.png" width=60% />


2) 출금
로그인 때 받은 토큰을 헤더에 입력

<img src="https://user-images.githubusercontent.com/51621520/141493053-b5421bec-91c7-481a-8a8c-6cb5759aca48.png" width=60% />

body에 계좌 번호, 출금할 금액, 적요를 입력

<img src="https://user-images.githubusercontent.com/51621520/141493113-2aa5f473-ab23-4c52-b75f-1c7c4fb9768b.png" width=60% />


3-1) 출금 성공

<img src="https://user-images.githubusercontent.com/51621520/141493172-236266f9-1250-4c62-87fb-bb8f9192fcc7.png" width=60% />


3-2) 출금 실패(존재하지 않는 계좌 번호)

<img src="https://user-images.githubusercontent.com/51621520/141493279-5c762887-284e-4d2e-a070-3b9cb433ea7d.png" width=60% />


3-3) 출금 실패(계좌 번호 미입력시)

<img src="https://user-images.githubusercontent.com/51621520/141493446-02d6ee74-3338-4df5-8883-b215fc82e20a.png" width=60% />


3-4) 출금 실패(출금 금액 미입력시)

<img src="https://user-images.githubusercontent.com/51621520/141493517-1de3c7c3-6f48-43d5-ab56-294d5316a815.png" width=60% />


3-5) 출금 실패(적요 미입력시)

<img src="https://user-images.githubusercontent.com/51621520/141493604-c9cbc6e4-b201-4630-895d-035999a71aa1.png" width=60% />


3-6) 출금 실패(출금 금액이 계좌 잔액보다 많은 경우)

<img src="https://user-images.githubusercontent.com/51621520/141493871-3f7aa683-cfaf-44c6-8713-c5eceff0c2a3.png" width=60% />


3-7) 출금 실패(계좌의 소유주가 아닌 경우)

<img src="https://user-images.githubusercontent.com/51621520/141494052-bf50d779-5b80-480c-b9e7-3f6a01469764.png" width=60% />


## 6. 입금 내역 조회
1) 로그인
body에 로그인 정보 입력

<img src="https://user-images.githubusercontent.com/51621520/141490738-71ff6cd2-b8e3-4df7-98ce-d9dd987ccd5b.png" width=60% />


2) 입금 내역 조회
로그인 때 받은 토큰을 헤더에 입력

<img src="https://user-images.githubusercontent.com/51621520/141494667-09acbc93-d3e0-43b5-a010-c23715ba0a31.png" width=60% />

query 파라미터로 계좌 번호(account_id), 페이지(page), 입/출금 종류(trans_type)을 입력. 입금의 경우 종류는 'in'으로 입력.
거래 날짜 필터링을 입력하지 않으면 3개월 전부터 오늘까지의 거래내역이 조회됨.

<img src="https://user-images.githubusercontent.com/51621520/141494951-fa1f02c6-686a-404f-b7fb-119177c1645c.png" width=60% />


3-1) 입금 내역 조회 성공

<img src="https://user-images.githubusercontent.com/51621520/141506559-d0beaa93-29de-44aa-b8ca-574ad022c88f.png" width=60% />


3-2) 입금 내역 조회 성공(거래일시 필터링)
query 파라미터로 계좌 번호(account_id), 페이지(page), 입/출금 종류(trans_type(in)), 시작 일시(startDate), 종료 일시(endDate)를 입력.
시작 일시와 종료 일시는 'YYYY-MM-DD' 형태로 입력.

<img src="https://user-images.githubusercontent.com/51621520/141509071-fe4d3ce5-1445-489f-8d96-368c7dd3c36d.png" width=60% />

<img src="https://user-images.githubusercontent.com/51621520/141509119-b0e32e0e-ef1d-4d28-950c-22e7a91c0ec4.png" width=60% />


3-3) 입금 내역 조회 실패(계좌 번호 미입력)

<img src="https://user-images.githubusercontent.com/51621520/141509384-4067bf23-c50e-4370-a615-fa0a1b5b050a.png" width=60% />


## 7. 출금 내역 조회
1) 로그인
body에 로그인 정보 입력

<img src="https://user-images.githubusercontent.com/51621520/141490738-71ff6cd2-b8e3-4df7-98ce-d9dd987ccd5b.png" width=60% />


2) 출금 내역 조회
로그인 때 받은 토큰을 헤더에 입력

<img src="https://user-images.githubusercontent.com/51621520/141509738-fd9b5f9b-fc20-4415-8a4b-ef63b7768572.png" width=60% />

query 파라미터로 계좌 번호(account_id), 페이지(page), 입/출금 종류(trans_type)을 입력. 출금의 경우 종류는 'out'으로 입력.
거래 날짜 필터링을 입력하지 않으면 3개월 전부터 오늘까지의 거래내역이 조회됨.

<img src="https://user-images.githubusercontent.com/51621520/141509925-dffa1146-27c0-4ebe-8bc3-552d2d7c49ae.png" width=60% />


3-1) 출금 내역 조회 성공

<img src="https://user-images.githubusercontent.com/51621520/141510210-eb9a275a-bae7-4add-bcfc-0d1c96611907.png" width=60% />


3-2) 출금 내역 조회 성공(거래일시 필터링)
query 파라미터로 계좌 번호(account_id), 페이지(page), 입/출금 종류(trans_type(out)), 시작 일시(startDate), 종료 일시(endDate)를 입력.
시작 일시와 종료 일시는 'YYYY-MM-DD' 형태로 입력.

<img src="https://user-images.githubusercontent.com/51621520/141510314-ccc0240f-10c6-4ad7-9b5b-eb89ce8cec50.png" width=60% />

<img src="https://user-images.githubusercontent.com/51621520/141510387-c4961d75-c89d-4f8c-adfd-6e1713dfea0a.png" width=60% />


3-3) 출금 내역 조회 실패(계좌 번호 미입력)

<img src="https://user-images.githubusercontent.com/51621520/141510462-a85c0d15-49a1-4842-970e-c8b572a80b9b.png" width=60% />
