- `GET /news/:category/:title`:
  * description: 특정 id의 뉴스
  * example:
```json
{
  "content": "내용...."
}
```
- `GET /news`:
  * description: 뉴스 가져오기
  * query parameter:
    - ~random: "t"/"f"~
      ~* 참이면 랜덤, 거짓이면 제목 알파벳 순서대로~ 항상 랜덤
    - category: 1, 2, 3, 4
      * 1,2,3,4차 산업혁명 의미
    - amount: 숫자
      * 줄 뉴스의 개수
  * example:
```json
[
{
  "title": "뉴스 제목 1",
  "category": 1-4까지 숫자,
  "preview": src
},
{
  "title": "뉴스 제목 2",
  "category": 1-4까지 숫자,
"preview": src
}
]
```
- `POST /news`:
  * description: 뉴스 업로드
  * example:
```json
{
  "title": "뉴스 제목",
  "category": 1-4까지 숫자,
  "content": "내용"
}
```