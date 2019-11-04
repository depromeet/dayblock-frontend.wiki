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

# Schedule & Task

## 블록 목록 Block List
> user id 값에 해당하는 블록 리스트 목록을 반환합니다.
### URL
`/blocks/`
### Method
`GET`

### Header
| Headers Key | Headers Value    | 설명                      | Required |
|------------ |----------------- |------------------------- |--------- |
| Auth        | JWT 123*\*\***   | 로그인으로 받은 Token 값 입력  | True     |

### Success Response
* HTTP Status code `200`
#### Content
```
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
```
{
   "detail": "Not found."
}
```

## 블록 내 할일 목록 Task List
> 오늘 날짜에 해당하는 Task의 리스트 목록을 반환합니다.
* **URL** `/tasks/`

* **Method** `POST`
### Header
| Headers Key | Headers Value    | 설명                      | Required |
|------------ |----------------- |------------------------- |--------- |
| Auth        | JWT 123*\*\*** | 로그인으로 받은 Token 값 입력 | True      |
### Data Params
| Key      | Description        | Value                                         | Type     | Required |
|--------- |--------------------|---------------------------------------------- |--------- |--------- |
| date     | 받아올 할일의 날짜     | 2019.03.03                                     | String   | True     |

### Success Response
* HTTP Status code
`200`
#### Content

```
{
   "result": {
      // 첫번째 요소는 block 정보
      "block_info": {
         "block_id": 1,
         "block_title": "skuukzky diary",
         "block_type": 1, // 1 = 개인 블록, 2 = 팀 블록(팀블록은 추후개발)
         "block_date": "2019.11.09",
      },
      "Todo": [
         {      
            "task_id": 1,
            "task_type":1, // 0 = DONE, 1 = TODO, 2 = URGENCY
            "order": 0, // 0,1,2 순(array의 index와 동일하지만 별도로 관리)
            "note": "Research and strategy for upcoming projects.",
            "memo": [
               "1차 수정 완료",
               "최종 제출본 완료",
               "(진짜) 최종 제출본 완료 - 변경없음",
               "2019.11.03(진짜진짜) 최종 제출본 완료"
            ],
            "date": "2019.11.09",
            "start_time": "11:30",
            "end_time": "13:00",
         },
         {      
            "task_id": 2,
            "task_type":1,
            "order": 1,
            "note": "Research and strategy for upcoming projects.",
            "memo": ["11월 9일 발표 PPT", ...],
            "date": "2019.11.09",
            "start_time": "", // 24HR, 시간이 지정되지 않은 task는 time이 빈 값으로 옴
            "end_time": "", // start 시간이 있으면 end도 있어야 하며, 둘 중 하나만 있는 경우는 없음
         },
         {      
            "task_id": 5,
            "task_type":1,
            "order": 2,
            "note": "Research and strategy for upcoming projects.",
            "memo": ["나는 오늘도 눈물을 흘린다...", ...],
            "date": "2019.11.09",
            "start_time": "",
            "end_time": "",
         },
      ],
      "Urgency": [
         {      
            "task_id": 6,
            "task_type":2,
            "order": 0,
            "note": "Research and strategy for upcoming projects.",
            "memo": ["11월 9일 발표 PPT", ...],
            "date": "2019.11.09",
            "start_time": "",
            "end_time": "",
         },
      ],
      "Done": [
         {      
            "task_id": 6,
            "task_type":0,
            "order": 0,
            "note": "Research and strategy for upcoming projects.",
            "memo": ["11월 9일 발표 PPT", ...],
            "date": "2019.11.09",
            "start_time": "",
            "end_time": "",
         },
      ]
   ]
}
```
### Error Response
* HTTP Status code `404`
#### Content
```
{
   "detail": "Not found."
}
```

## task의 시작, 종료시간 설정 Edit TaskTime
> task의 시작, 종료 시간만을 설정하거나 변경합니다.(일일 스케줄을 짜기 위해 사용)

* **URL** `/tasks/<task_id>`
* **Method** `PATCH`
### Header
| Headers Key | Headers Value    | 설명                      | Required |
|------------ |----------------- |------------------------- |--------- |
| Auth        | JWT 123*\*\***   | 로그인으로 받은 Token 값 입력  | True     |

### Data Params
| Key       | Description        | Value                                         | Type     | Required |
|---------- |--------------------|---------------------------------------------- |--------- |--------- |
| task_id   | 수정할할 task id       | 5                                             | Integer | True     |
| start_time| task의 시작시간       | "11:00"                                       | String  | True     |
| end_time  | tsak의 종료시간       | "13:00"                                       | String   | True    |

### Success Response
* HTTP Status code `200`
#### Content
```
{
   없음(HTTP Status Code만 보냄)
}
```
### Error Response
* HTTP Status code `400`
#### Content
```
   // 필드를 입력하지 않았을 경우
   {
      "task_id":"This field may not be blank.",
      "start_time": "This field may not be blank.",
      "end_time": "This field may not be blank."
   }
```
```
   // 로그인하지 않은 유저가 접근했을 경우 (토큰이 없는 경우)
   {
      "detail": "You do not have permission to perform this action."
   }
```
* HTTP Status code `401 Unauthorized`
```
   // 권한없는 다른 유저가 접근했을 경우 (토큰이 일치하지 않는 경우)
   {
      "detail": "Invalid token."
   }
```

## task 추가하기 Add Task
> block에 task(진행상황 구분)를 추가합니다.
* **URL** `/tasks`
* **Method** `POST`
### Header
| Headers Key | Headers Value    | 설명                      | Required |
|------------ |----------------- |------------------------- |--------- |
| Auth        | JWT 123*\*\*** | 로그인으로 받은 Token 값 입력 | True      |
### Data Params
| Key       | Description        | Value                                         | Type     | Required |
|---------- |--------------------|---------------------------------------------- |--------- |--------- |
| task_type | task가 속할 블록 타입  | 0 = DONE, 1 = TODO, 2 = URGENCY               | Integer | True     |
| order     | 블록 내 순서          | 1                                             | Integer | True     |
| note      | task에 대한 설명      | "레포트 제출하기"                                 | String   | True    |
| memo      | task에 속한 메모      | ["초고1","검수본","최종본"...]                    | Array    | False    |
| date      | task의 날짜          | "2019.11.09"                                  | String   | True     |
| start_time| task의 시작시간       | "11:00"                                       | String  | False     |
| end_time  | tsak의 종료시간       | "13:00"                                       | String   | False    |



### Success Response
* HTTP Status code `200`
#### Content
```
{
   "result": // 추가한 태스트(Inserted)를 반환
      {      
            "task_id": 5,
            "task_type":1,
            "order": 2,
            "note": "Research and strategy for upcoming projects.",
            "memo": ["나는 오늘도 눈물을 흘린다...", ...],
            "date": "2019.11.09",
            "start_time": "",
            "end_time": "",
      }
}
```
### Error Response
* HTTP Status code `400`
#### Content
```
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
```
   // 로그인하지 않은 유저가 접근했을 경우 (토큰이 없는 경우)
   {
      "detail": "You do not have permission to perform this action."
   }
```
* HTTP Status code `401 Unauthorized`
```
   // 권한없는 다른 유저가 접근했을 경우 (토큰이 일치하지 않는 경우)
   {
      "detail": "Invalid token."
   }
```

## task 수정하기 Edit Task
> block에 task(진행상황 구분)를 추가합니다.
* **URL** `/tasks`
* **Method** `PUT`
### Header
| Headers Key | Headers Value    | 설명                      | Required |
|------------ |----------------- |------------------------- |--------- |
| Auth        | JWT 123*\*\***   | 로그인으로 받은 Token 값 입력 | True      |
### Data Params
| Key       | Description        | Value                                         | Type     | Required |
|---------- |--------------------|---------------------------------------------- |--------- |--------- |
| task_id   | 수정할 task id       | 5                                             | Integer  | True     |
| task_type | task가 속할 블록 타입  | 0 = DONE, 1 = TODO, 2 = URGENCY               | Integer  | True     |
| order     | 블록 내 순서          | 1                                             | Integer  | True     |
| note      | task에 대한 설명      | "레포트 제출하기"                                 | String   | True     |
| memo      | task에 속한 메모      | ["초고1","검수본","최종본"...]                    | Array     | False    |
| date      | task의 날짜          | "2019.11.09"                                  | String   | True     |
| start_time| task의 시작시간       | "11:00"                                       | String   | False    |
| end_time  | tsak의 종료시간       | "13:00"                                       | String   | False    |



### Success Response
* HTTP Status code `200`
#### Content
```
{
   "result": // 수정한 태스트(Inserted)를 반환
      {      
            "task_id": 5,
            "task_type":1,
            "order": 2,
            "note": "Research and strategy for upcoming projects.",
            "memo": ["나는 오늘도 눈물을 흘린다...", ...],
            "date": "2019.11.09",
            "start_time": "",
            "end_time": "",
      }
}
```
### Error Response
* HTTP Status code `400`
#### Content
```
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
```
   // 로그인하지 않은 유저가 접근했을 경우 (토큰이 없는 경우)
   {
      "detail": "You do not have permission to perform this action."
   }
```
* HTTP Status code `401 Unauthorized`
```
   // 권한없는 다른 유저가 접근했을 경우 (토큰이 일치하지 않는 경우)
   {
      "detail": "Invalid token."
   }
```

## task 삭제하기 Delete Task
> task(진행상황 구분)를 삭제합니다.
* **URL** `/tasks/<task_id>`
* **Method** `DELETE`
### Header
| Headers Key | Headers Value    | 설명                      | Required |
|------------ |----------------- |------------------------- |--------- |
| Auth        | JWT 123*\*\***   | 로그인으로 받은 Token 값 입력 | True      |

### Success Response
* HTTP Status code `200`
#### Content
```
{
   없음(HTTP Status Code만 보냄)
}
```
### Error Response
* HTTP Status code `400`
#### Content
```
   // 로그인하지 않은 유저가 접근했을 경우 (토큰이 없는 경우)
   {
      "detail": "You do not have permission to perform this action."
   }
```
* HTTP Status code `401 Unauthorized`
```
   // 권한없는 다른 유저가 접근했을 경우 (토큰이 일치하지 않는 경우)
   {
      "detail": "Invalid token."
   }
```