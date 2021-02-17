|Function|URL|Method|
|--------|---|------|
|글 저장|/diary/save|POST|

<br>

## Request
```json
{
    "title": "코로나 탈출기",
    "start_date" : "2020-02-03",
    "finish_date" : "2020-02-06",
    "location": "서울 송파구",
    "emotion": "Happy",
    "content": "짱 잼 bb"
}
```

<br>

## Response

### ⭕️ Success
```json
{
    "status": "200"
}
```

### ❌ Fail