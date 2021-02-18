|Function|URL|Method|
|--------|---|------|
|글 저장|/diary/save|POST|

<br>

## Request
```json
{
    "emotion": "Happy",
    "start_date" : "2020-02-03",
    "finish_date" : "2020-02-06",
    "title": "코로나 탈출기",
    "location": "서울 송파구",
    "content": "짱 잼 bb",
    "attachment": "[file array]"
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