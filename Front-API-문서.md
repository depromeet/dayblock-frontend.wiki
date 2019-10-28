# Home

### 메인 화면 블록 목록
**method**: `GET`

**url**: `/blocks`

**보내는 데이터 구조**
```
{userId: string}
```

**받아오길 기대하는 데이터 구조**
```
[{
   블록 이름:String,
   블록 태그: [String],
   블록 ID: Numeric or String,  //Main블록 id는 고정값이였으면 좋겠습니다.
   블록 유형: enum(ex)PERSONAL, TEAM) or boolean (ex) isTeam: true),
   블록 생성 일자: Date,
   블록 멤버: {인원: Numeric, 멤버: [id...] (3명 정도만 보내주면 될 것 같음)}, //
   isAccept: boolean,
   블록 달성률: Numeric(반올림 또는 버림),
}, ...]
```
### 메인 화면 > 블록 생성
**method**: `POST`

**url**: `/block`

**보내는 데이터 구조**
```
{
    userId: string,
    블록 이름: String,
    블록 태그: [String],
    블록 유형: enum(ex)PERSONAL, TEAM) or boolean (ex) isTeam: true),
    블록 멤버: [String],
    블록 생성자(관리자): String, 
    //블록 프로필 사진: 일단 블록 이름 첫글자로 하겠습니다.... 
}
```

**받아오길 기대하는 데이터 구조**
```
{result: "SUCCESS"}
```

---
# Schedule
---
## 블록 목록 Block List
> user id 값에 해당하는 블록 리스트 목록을 반환합니다.
### URL
`/user/<user_id>/blocks/`
### Method
`GET`

### Header
| Headers Key | Headers Value    | 설명                      | Required |
|------------ |----------------- |------------------------- |--------- |
| Auth        | JWT 123*\*\*** | 로그인으로 받은 Token 값 입력 | True      |

### Success Response
* HTTP Status code `200`
#### Content
```json
{
   "result": [
      {
         "block_id": 1, // 선택해 block 데이터를 가져올 때 보낼 블록의 고유 키입니다.
         "block_title": "skuukzky diary" // 해당 block의 제목입니다.
      },{
         "block_id": "2",
         "block_title": "Interview"
      },
      ...
   ]
}
```
### Error Response
* HTTP Status code `404`
#### Content
```json
{
   "detail": "Not found."
}
```
---
## 블록 내 할일 목록 Task List
> block id 값에 해당하는 Task의 리스트 목록을 반환합니다.
* URL
`/blocks/<block_id>/tasks`
* Method
`GET`

### Header
| Headers Key | Headers Value    | 설명                      | Required |
|------------ |----------------- |------------------------- |--------- |
| Auth        | JWT 123*\*\*** | 로그인으로 받은 Token 값 입력 | True      |

### Success Response
* HTTP Status code
`200`
#### Content

```json
{
   "result": [
      // 첫번째 요소는 block 정보
      {
         "block_id": 1,
         "block_title": "skuukzky diary",
         "block_type": 1 // 1 = 개인 블록, 2 = 팀 블록
      },
      // 두번째 요소는 Backlog(idx 1)
      [
         {      
            "task_id": 1,
            "priority": "High Priority",
            "note": "Research and strategy for upcoming projects.",
            // "comment_count": 1, 개인 블록은 코멘트 count가 어떻게 되어야 하지?
            "isAttachment": false, // 개인 블록은 멤버 리스트 없이 끝.
         },{
            "task_id": 2,
            "priority": "Med Priority",
            "note": "Account profile flow diagrams.",
            "comment_count": 1,
            "isAttachment": true,
            "member_list": [ // 팀블록의 경우 멤버 리스트를 추가로 보내줌.
               {
                  "member_name": "skuukzky",
                  "member_img": "http://localhost:8080/static/placeholder/placeholder_member.png"
               }, {
                  "member_name": "minjung0139",
                  "member_img": "http://localhost:8080/static/placeholder/placeholder_member.png"
               },
               ...
            ],
         },
      ],
      // 세번째 요소는 In Progress(idx 2)
      [
         {
            "task_id": 1,
            "priority": "High Priority",
            "note": "Research and strategy for upcoming projects.",
            "comment_count": 1,
            "isAttachment": false,
         },
         ...
      ],
      // 네번째 요소는 Review (idx 3)
      [
         {
            "task_id": 1,
            "priority": "High Priority",
            "note": "Research and strategy for upcoming projects.",
            "comment_count": 1,
            "isAttachment": false,
         },
         ...
      ],
      // 다섯번째 요소는 Complete (idx 4)
      [
         {
            "task_id": 1,
            "priority": "High Priority",
            "note": "Research and strategy for upcoming projects.",
            "comment_count": 1,
            "isAttachment": false,
         },
         ...
      ]
   ]
}
```
### Error Response
* HTTP Status code `404`
#### Content
```json
{
   "detail": "Not found."
}
```
---
## 블록 내 할일 추가하기 Add Task
> block에 task(진행상황 구분)를 추가합니다.
### URL
`/tasks`
### Method
`POST`
### Header
| Headers Key | Headers Value    | 설명                      | Required |
|------------ |----------------- |------------------------- |--------- |
| Auth        | JWT 123*\*\*** | 로그인으로 받은 Token 값 입력 | True      |
### Data Params
| Key      | Description        | Value                                         | Type     | Required |
|--------- |--------------------|---------------------------------------------- |--------- |--------- |
| block_id | 추가할 블록 아이디     |                                                | Integer | True     |
| b_code   | 진행상황 보드 코드     | Backlog=1, In Progress=2, Review=3, Complete=4 | Integer | True     |
| priority | 우선순위             | High, Med, Low                                | String   | True     |
| note     | 해야 할 일 설명       | 코딩 공부하기                                     | String  | False     |
| link     | 관련 링크            | www.naver.com                                 | String   | False    |



### Success Response
* HTTP Status code `200`
#### Content
```json
{
   "result": 
      {  // 새로 추가한 task를 반환해줍니다.
         "task_id": 3,
         "priority": "High Priority",
         "note": "Research and strategy for upcoming projects.",
         "comment_count": 0,
         "isAttachment": false, // 등록시 링크가 있었다면 true
      }
}
```
### Error Response
* HTTP Status code `400`
#### Content
```json
   // 필드를 입력하지 않았을 경우
   {
      "block_id": [
         "This field may not be blank."
      ],
      "b_code": [
         "This field may not be blank."
      ],
      "priority": [
         "This field may not be blank."
      ]
   }
```
```json
   // 로그인하지 않은 유저가 접근했을 경우 (토큰이 없는 경우)
   {
      "detail": "You do not have permission to perform this action."
   }
```
* HTTP Status code `401 Unauthorized`
```json
   // 권한없는 다른 유저가 접근했을 경우 (토큰이 일치하지 않는 경우)
   {
      "detail": "Invalid token."
   }
```