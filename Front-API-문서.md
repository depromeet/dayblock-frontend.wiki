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


# Scedule