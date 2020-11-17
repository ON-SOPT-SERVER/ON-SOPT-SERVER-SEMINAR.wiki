## [POST] 회원가입

| 메소드 | 경로                 | 짧은 설명                 |
| ------ | -------------------- | ------------------------- |
| POST    | /users/signup/ | 회원가입 기능 |
### 요청 헤더
```json
Content-Type: application/json
```
### 요청 바디
| key   | 설명   | 타입   | 비고     |
| ----- | ------ | ------ | -------- |
| email | 로그인 이메일 | String | NOT-NULL |
| password | 로그인 비밀번호| String | NOT-NULL |
| userName | 회원이름 | String | NOT-NULL |

### 응답 바디
| key                        | 설명                        | 타입    | 비고          |
| -------------------------- | --------------------------- | ------- | ------------- |
| id         | user 인덱스                | int  |               |
| email         | 이메일                  | String  |               |
| userName         |  이름                 | String  |               |
| password       | 해싱된 비밀번호                  | String  |               |

#### 성공
```json
{
    "status": 200,
    "success": true,
    "message": "회원 가입 성공.",
    "data": {
        "id": 2,
        "email": "dudgns4tp@naver.com",
        "password": "+4x9KTlP9sRwau8M/Czkiw2txbDKZJ+z0nEJf4GV18Sr/ePEMr7NYNz2d/h5dlqa2y1DSb7y2hdPJGQTFMwWOw==",
        "userName": "영훈",
        "salt": "XqXY6ulbnVtSVbu56/qeQ7Kn1K9+UCW8Ufm3E8MfhjR1uoOIipB3DT2G6/LeGvGEBmjljkr2Env9uKlplX3C0Q=="
    }
}
```

#### 실패
* Request null values (email, password, userName 값이 들어오지 않음) 
```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
}
```

* Already Email (중복된 이메일) 
```json
{
    "status": 400,
    "success": false,
    "message": "이미 존재하는 이메일 입니다."
}
```

* 서버 내부 에러
```json
{
    "status": 500,
    "success": false,
    "message": "회원 가입 실패"
}
```
------
