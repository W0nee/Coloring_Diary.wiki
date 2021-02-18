|Function|URL|Method|
|--------|---|------|
|전체 글 보기 => 삭제|/mypage/diary/delete|POST|

<br>

## Request
```json
{
    "id" : 1
}
```

<br>

## Response

### ⭕️ Success
```json
{
    "data" : [ 
         { 
            "year" : "1995",
            "month" : "02",
            "day" : "15",
            "title" : "코로나 탈출기"
         }
    ]
}
```

### ❌ Fail