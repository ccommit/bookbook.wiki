## 글 작성 시퀀스
```mermaid
sequenceDiagram
    autonumber
    participant User
    participant Controller
    participant Validation
    participant Service
    participant Service
    participant Book DB
    participant Post DB
    User ->> +Controller: 글 작성 버튼 클릭
    Controller ->> +Validation: 로그인한 유저 정보 확인
    Validation -->> -Controller: 
    Controller ->> +Book DB: 책 정보 검색
    Book DB -->> -Controller: 
    Controller ->> +Validation: 책, 내용, 책 정보 null 체크
    Validation -->> -Controller: 
    Validation ->> Service:  
    Service ->> +Post DB: Post 테이블에 게시글, 유저, 책 정보 INSERT
    Post DB -->> -Controller: 
    Controller ->> -User: 글 정상 등록
```

## 팔로우 유저 글(=관심글) 조회 시퀀스
```mermaid
sequenceDiagram
    autonumber
    participant User
    participant Controller
    participant Validation
    participant Service
    participant Service
    participant follow DB
    participant Post DB
    User ->> +Controller: 관심글 버튼 클릭
    Controller ->> +Validation: 로그인한 유저 정보 확인
    Validation -->> -Controller: 
    Controller ->> +follow DB: 팔로우 목록 가져오기
    follow DB -->> -Controller: 
    Validation ->> Service:  
    Service ->> +Post DB: Post 테이블에서의 작성자 ID값과 팔로우 목록에 있는 ID값이 일치하는 글 정보 최신순으로 가져오기
    Post DB -->> -Controller: List<PostOfFollowingUsers>
    Controller ->> -User: 관심글 정상 조회
```