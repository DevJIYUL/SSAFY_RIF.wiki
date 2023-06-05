## API 명세서

### 로그인
```
POST /api/login

Host: localhost

Content-Type: application/json
Content-Length: 51

body : {
    "id" : "088269",
    "password" : "1234"
}
```

### member 조회
```
GET /api/member?uid=uid 

Host: localhost

header :{
	access-token: testAccessToken
}
```

### log 삽입
```
POST /api/log 

Host: localhost
header : {
	access-token: testAccessToken,
	Content-Type: application/json,
	Content-Length: 157
}
body : {
    "member_uid" : "testuid",
    "plastic_total" : 10,
    "plastic_ok" : 3,
    "can_total" : 5,
    "can_ok" : 3,
    "advice_ignored" : "true"
}
```

### 회원 정보 확인(정보)
```
GET /api/user?uid=test

Host: localhost
```

### 회원 정보 확인(업적)
```
GET /api/user/achievement?uid=testuid

Host: localhost
```

### 회원 정보 확인(대표뺏지)
```
GET /api/user/badge?uid=testuid

Host: localhost
```

### 유저검색(이름)
```
GET /api/search/user?name=송지율

Host: localhost
```

### 로그 확인
```
GET /api/log 

Host: localhost

access-token: testaccesstoken
Content-Type: application/json
Content-Length: 25

body : {
    "pageIndex" : 0
}
```

### 전체 뱃지,업적 정보 확인
```
GET /api/reward?reward_type=badge 

Host: localhost

access-token: testaccesstoken
```
### 대표 뱃지 설정/해제
```
PUT /api/user/badge?reward_id=3 

Host: localhost

access-token: testaccesstoken
```

### 프로필 사진/닉네임 변경
```
PUT /api/user 

Host: localhost
header : {
	access-token: testtoken
	Content-Type: application/json
	Content-Length: 62
}
body : {
    "profile_img_path_id" : 1,
    "nickname" : "ssafy"
}
```

### 랭킹 반환
```
GET /api/ranking 

Host: localhost

access-token: test-token
```

### 뽑기
```
PUT /api/gatcha 

Host: localhost

access-token: test-token
```