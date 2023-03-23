
## 줄서기 플랫폼
### 행사 도메인 CRUD 기능
### 고객사 도메인 CRUD 기능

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
### 고객사 작업열 검증 조회 기능 
### 고객사 작업 종료 기능
### 대기열 -> 작업열 이동 기능
### 대기열 및 작업열 만료시간 체크 기능

--- 
## 비실물 이커머스


