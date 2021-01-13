|Function|URL|Method|
|--------|---|------|
|구글 로그인|/users/login/google|GET|

<br>

## Request

<br>

## Response

### ⭕️ Success
#### 장소 검색 -> 기록 작성 순
```json
{
    "status" : "201",
    "address" : "서울 송파구 (올림픽 공원)" 
}
```

#### 지도 클릭 -> 기록 작성 순
```json
{
    "status" : "201",
    "address" : "", 
}
```

### ❌ Fail