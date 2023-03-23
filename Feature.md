## 줄서기 플랫폼

### 행사 도메인 CRUD 기능
1. 행사는 고객사만 생성가능하다. 

아래 키워드는 필수 파라미터 NOT NULL
```
1.  행사 이름 (option)
2.  행사 설명 (option)
3.  행사 장소 (option)
4.  행사 시간 (from ~ to) (option)
5.  인원 (option)
6.  대기열 운영 시간 (필수)
7.  종류 (option)
8.  작업열 크기 (필수)
9.  작업열 접근 시간 (필수)
10.  redirectUrl (option)
```

--- 

### 고객사 도메인 CRUD 기능
- crud가 API 필요할까요 ? 
- 직접 디비에 넣는다.  or API를 만든다. 혹시 모르니 
- 추후에 관리자 페이지가 생성되면 필요 

--- 
### 사용자 인증 기능
1. 사용자는 고객사 서버에 인증을 요청한다. 
2. 고객사는 대기열의 서버에 인증을 요청하며, 대기열은 JWT 토큰을 발급한다.
3. 고객사는 발급 받은 JWT 토큰을 사용자에게 전달한다.

#### Request

```
Authorization : ClientId :(StringToSign를 ClientSecret으로 Hmac 암호화)

{
	"userId" : "", // 유저 식별자
	"eventId" : "" // 이벤트 식별자
}
```

#### Response

```
{
    "accessToken" : JWT 토큰
}
```
---

### 사용자 대기열 진입 기능
1. 토큰이 대기열에서 발급한것인지 검증
2. 행사에 맞는 대기열인지 검증
3. 대기열 진입여부 정보 응답

#### Request

```
"clientId" : String, // 고객사 식별자
"Authorization" : accessToken, // 접속 클라이언트의 식별자

{
	"eventId" : String // 이벤트 식별자 //uri
}
```

#### Response

```
{
	"status" : Enum( WAIT , ENTER ), // 고객의 현재 상태
	"expectedInfo" : {  // 대기 정보
			time : ISO-8601(hh:mm:ss+09:00), // 남은 시간(기준 시간 명시)
			order : Int      // 대기 순번
	}
}
```

--- 

### 사용자 대기열 조회 기능

-   특정시간 마다 API 호출하여 현재 고객의 순번을 확인한다.
-   고객이 작업열에 들어 갈 수 있는지 판단한다.
    -   작업열에 들어 갈 수 있으면 status : ENTER
    -   작업열에 들어 갈 수 있으면 status : WAIT
-   대기열 만료 시간을 업데이트 한다.
	- 시간은 폴링 시간에 비례해서 정한다. 

#### Request

```
"clientId" : String // 고객사 식별자
"Authorization" : accessToken // 접속 유저의 식별자

{
	"eventId" : String // 이벤트 식별자
}
```

#### Response

```
{
	"status" : Enum( WAIT , ENTER ), // 고객의 현재 상태
	"expectedInfo" : {  // 대기 정보
			time : ISO-8601(hh:mm:ss+09:00), // 남은 시간(기준 시간 명시)
			order : Int      // 대기 순번
	}
}
```

--- 


### 사용자 대기열 조회 기능
### 고객사 작업열 검증 조회 기능 
### 고객사 작업 종료 기능
### 대기열 -> 작업열 이동 기능
### 대기열 및 작업열 만료시간 체크 기능

--- 
## 비실물 이커머스


