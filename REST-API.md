- `GET /news/:id`:
  * description: 특정 id의 뉴스
  * example:
```json
{
  "title": "뉴스 제목",
  "date": "yyyy-mm-dd",
  "preview": "base64로 인코딩 된 이미지",
  "content": "내용...."
}
```
- `GET /news`:
  * description: 뉴스 가져오기
  * query parameter:
    - ~random: "t"/"f"~
      ~* 참이면 랜덤, 거짓이면 제목 알파벳 순서대로~ 항상 랜덤
    - category: 1, 2, 3, 4, 5
      * 1,2,3,4차 산업혁명 의미
      * 5는 새로 작성된 기사
    - amount: 숫자
      * 줄 뉴스의 개수
  * example:
```json
[
{
  "title": "뉴스 제목 1",
  "date": "yyyy-mm-dd",
  "preview": "base64로 인코딩 된 이미지",
  "content": "내용...."
},
{
  "title": "뉴스 제목 2",
  "date": "yyyy-mm-dd",
  "preview": "base64로 인코딩 된 이미지",
  "content": "내용...."
}
]
```
- `POST /news`:
  * description: 뉴스 업로드
  * example: `GET /news/:id` 와 동일