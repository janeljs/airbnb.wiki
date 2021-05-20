> **백엔드 url의 경우 앞에 /api 붙이기**

### 기본 페이지
```
GET /
```
- response: 모든 페이지 정보를 로딩
   - 배경 이미지 (미디어쿼리 적용시 사이즈별로)
   - 가까운 여행지 둘러보기
   - 어디에서나, 여행은 살아보는 거야!
```json
{
    "backgroundImages": [
        "https://a0.muscache.com/im/pictures/ddc7f01f-3fb3-483c-87e6-701dad52c930.jpg?im_w=2560",
        "https://a0.muscache.com/im/pictures/4e9fc041-1c7e-4f2d-b2bd-52c9cdc6a512.jpg?im_w=1440",
        "https://a0.muscache.com/im/pictures/ddc7f01f-3fb3-483c-87e6-701dad52c930.jpg?im_w=960",
        "https://a0.muscache.com/im/pictures/b65bef33-07be-4c55-b613-bb990193e8f6.jpg?im_q=highq&im_w=720"
    ],
    "nearbyDestinations": [
        {
            "name": "서울",
            "hourDrive": 2.5,
            "image": "https://a0.muscache.com/im/pictures/71e23854-a3c7-491c-b715-6e86233a293f.jpg?im_q=medq&im_w=240"
        },
        {
            "name": "인천",
            "hourDrive": 1.0,
            "image": "https://a0.muscache.com/im/pictures/31e445ed-8b69-477b-aefd-d04dae6d0bb1.jpg?im_q=medq&im_w=240"
        },
        {
            "name": "의정부시",
            "hourDrive": 3.0,
            "image": "https://a0.muscache.com/im/pictures/f98fbb2e-9e10-4514-b4a7-02c467e1da03.jpg?im_q=medq&im_w=240"
        },
        {
            "name": "대구",
            "hourDrive": 4.0,
            "image": "https://a0.muscache.com/im/pictures/f7736f4a-f8b9-4527-b46c-d0d8df856984.jpg?im_q=medq&im_w=240"
        },
        {
            "name": "대전",
            "hourDrive": 5.0,
            "image": "https://a0.muscache.com/im/pictures/a0eb36e7-b468-4c5e-93b2-819e793563b2.jpg?im_q=medq&im_w=240"
        },
        {
            "name": "광주",
            "hourDrive": 4.0,
            "image": "https://a0.muscache.com/im/pictures/087a8dff-a609-4084-86db-f45051c6f23a.jpg?im_q=medq&im_w=240"
        },
        {
            "name": "수원시",
            "hourDrive": 1.0,
            "image": "https://a0.muscache.com/im/pictures/926d56aa-8b36-4138-8eae-ad991868b858.jpg?im_q=medq&im_w=240"
        },
        {
            "name": "울산",
            "hourDrive": 4.5,
            "image": "https://a0.muscache.com/im/pictures/76e5f1c6-a788-418c-a28b-f0ee29cffd41.jpg?im_q=medq&im_w=240"
        }
    ],
    "liveAnywhere": [
        {
            "name": "자연을 만끽할 수 있는 숙소",
            "image": "https://a0.muscache.com/im/pictures/2f13349d-879d-43c6-83e3-8e5679291d53.jpg?im_w=480"
        },
        {
            "name": "독특한 공간",
            "image": "https://a0.muscache.com/im/pictures/36f53e61-db8d-403c-9122-5b761c0e4264.jpg?im_w=480"
        },
        {
            "name": "집 전체",
            "image": "https://a0.muscache.com/im/pictures/7d82ca14-56e5-4465-8218-dcfa7d69b6ac.jpg?im_w=480"
        },
        {
            "name": "반려동물 동반 가능",
            "image": "https://a0.muscache.com/im/pictures/10a638e1-6aff-4313-8033-1275cec83987.jpg?im_w=480"
        }
    ]
}
```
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
                "https://a0.muscache.com/im/pictures/a317fbfd-e121-4bcb-ac8b-f5720aaa016d.jpg?im_w=1200",
                "https://a0.muscache.com/im/pictures/8a518449-1d87-4f5b-91db-e40e759db974.jpg?im_w=720",
                "https://a0.muscache.com/im/pictures/cd05cf09-c7cf-4058-b6eb-f030bd4b76f4.jpg?im_w=720",
                "https://a0.muscache.com/im/pictures/4725d94b-3f3b-4567-b5d1-bb08a3a131a0.jpg?im_w=720",
                "https://a0.muscache.com/im/pictures/9273d0a4-a6de-422f-a33b-ea7f78c36504.jpg?im_w=720"
            ],
            "rating": 4.7,
            "title": "Seoul Sunday House",
            "pricePerNight": 85000
        }
    ],
    "인천": [
        {
            "roomImages": [
                "https://a0.muscache.com/im/pictures/miso/Hosting-44552310/original/3914cc46-8881-41cd-8090-33e679305107.jpeg?im_w=1200",
                "https://a0.muscache.com/im/pictures/67f4ea10-0e7e-41f5-a2b6-190215610d41.jpg?im_w=720",
                "https://a0.muscache.com/im/pictures/584e8ac9-67d8-4e27-a40c-d67293d298c0.jpg?im_w=720",
                "https://a0.muscache.com/im/pictures/5f1bc8eb-ddb6-4e4b-bc94-22c6fa740bb8.jpg?im_w=720",
                "https://a0.muscache.com/im/pictures/miso/Hosting-44552310/original/409863fc-7057-4f0e-93b2-3f0fa9daed17.jpeg?im_w=720"
            ],
            "rating": 4.23,
            "title": "제인네집",
            "pricePerNight": 994375
        },
        {
            "roomImages": [
                "https://a0.muscache.com/im/pictures/dd9e507a-ea75-4634-bbdd-77c2ceb9adbf.jpg?im_w=1200",
                "https://a0.muscache.com/im/pictures/b71b2c8d-5ca7-4326-aa59-9811985f7320.jpg?im_w=720",
                "https://a0.muscache.com/im/pictures/934d9bb8-0c34-4a3e-85f5-e7b722855b00.jpg?im_w=720",
                "https://a0.muscache.com/im/pictures/613cf352-4052-4ea3-ac14-8adad0836adb.jpg?im_w=720",
                "https://a0.muscache.com/im/pictures/ff0277b5-2013-4dca-af1d-83ace4ee875a.jpg?im_w=720"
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
```json
[
    {
        "roomImages": [
            "https://a0.muscache.com/im/pictures/miso/Hosting-44552310/original/3914cc46-8881-41cd-8090-33e679305107.jpeg?im_w=1200",
            "https://a0.muscache.com/im/pictures/67f4ea10-0e7e-41f5-a2b6-190215610d41.jpg?im_w=720",
            "https://a0.muscache.com/im/pictures/584e8ac9-67d8-4e27-a40c-d67293d298c0.jpg?im_w=720",
            "https://a0.muscache.com/im/pictures/5f1bc8eb-ddb6-4e4b-bc94-22c6fa740bb8.jpg?im_w=720",
            "https://a0.muscache.com/im/pictures/miso/Hosting-44552310/original/409863fc-7057-4f0e-93b2-3f0fa9daed17.jpeg?im_w=720"
        ],
        "rating": 4.23,
        "title": "제인네집",
        "pricePerNight": 994375
    },
    {
        "roomImages": [
            "https://a0.muscache.com/im/pictures/dd9e507a-ea75-4634-bbdd-77c2ceb9adbf.jpg?im_w=1200",
            "https://a0.muscache.com/im/pictures/b71b2c8d-5ca7-4326-aa59-9811985f7320.jpg?im_w=720",
            "https://a0.muscache.com/im/pictures/934d9bb8-0c34-4a3e-85f5-e7b722855b00.jpg?im_w=720",
            "https://a0.muscache.com/im/pictures/613cf352-4052-4ea3-ac14-8adad0836adb.jpg?im_w=720",
            "https://a0.muscache.com/im/pictures/ff0277b5-2013-4dca-af1d-83ace4ee875a.jpg?im_w=720"
        ],
        "rating": 4.73,
        "title": "갯배도보5분/스카이씨리조트1316호",
        "pricePerNight": 114375
    }
]
```


