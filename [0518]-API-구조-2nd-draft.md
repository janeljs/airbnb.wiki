> **백엔드 url의 경우 앞에 /api 붙이기**

### 기본 페이지
```
GET /
```
- response: 모든 페이지 정보를 로딩
   - 배경 이미지 (미디어쿼리 적용시 사이즈별로)
   - 가까운 여행지 둘러보기
   - 어디에서나, 여행은 살아보는 거야!

### 금액별 숙소 분포도 가져오기 
```
GET /priceList
```
response: 금액별 숙소 수

### 필터된 결과에 따라 여행지 정보 가져오기
### FE
```
GET /search/rooms
```
- query string: 지역 정보, 체크인 체크아웃 날짜, 게스트 인원 (null 가능, optional)
- response: 필터링된 예약 가능한 숙소 정보 
```
{
  "서울": [
    {
        "roomImages": [
             "http://image1",
             "http://image2",
             "http://image3",
             "http://image4"
       ],
      "rating": 4.7,
      "title": "Seoul Sunday House",
      "pricePerNight": 85000
    }
  ],
  "인천": [
    {
        "roomImages": [
             "http://image1",
             "http://image2",
             "http://image3",
             "http://image4"
       ],
      "rating": 4.23,
      "title": "제인네집",
      "pricePerNight": 994375
    },
    {
        "roomImages": [
             "http://image1",
             "http://image2",
             "http://image3",
             "http://image4"
       ],
      "rating": 4.73,
      "title": "갯배도보5분/스카이씨리조트1316호",
      "pricePerNight": 114375
    }
  ]
}
```

### iOS
```
GET /location
```
- query string: 검색어
- response: 검색어에 따른 주소
- 보류 (여유가 되면 like search/elastic search 중 하나 적용)
```
GET /search/rooms
```
- query string: 날짜, 가격, 게스트 인원 (null 가능, optional)
- response: 필터링된 예약 가능한 숙소 정보 

### 상세 페이지 / 모달
```
GET /rooms/{roomId}
```
- request path variable: roomId
- response: 숙소 정보

### 예약하기
```
POST /book/rooms/{roomId}
```
- request body: 사용자 정보, 체크인 체크아웃 날짜, 게스트 인원
- response: db에 저장된 예약 정보
    - 사진 추가해야 함

### 예약 취소
```
DELETE /cancel/rooms/{roomId}
```
- db에서 roomId에 해당하는 값 삭제 또는 soft delete

### 로그인
```
POST /login
```
- request body: 아이디, 비밀번호
- response: 토큰

### 위시리스트
```
POST /wish/rooms/{roomId}
```
- request: roomId
db에 home table에 heart 컬럼 true로 업데이트
200 status OK

### 위시리스트 조회
```
GET /wishlist
```
- response: 위시리스트로 등록된 숙소 목록
   - image 추가


