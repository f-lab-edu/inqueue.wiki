# 1. 대기열 진입을 위한 토큰 발급 & 인증
![issue_jwt_token_for_entering_queue](https://github.com/f-lab-edu/inqueue/assets/33423123/e71acbb7-fc6a-4736-81e1-e99428f2a0dd)

- ClientID, ClientSecret을 가진 `고객사 서버`를 통해서 JWT 토큰을 발급
- JWT토큰의 Claim에는 고객사를 식별하기 위한 ClientId, 해당 유저를 식별하기 위해 Inqueue서버에서 UUID로 만든 UserID를 포함

# 2. 대기열 & 작업열
- 대기열: 작업을 기다리며 대기중인 고객사 유저를 위한 열
- 작업열: 대기열을 빠져 나와 작업이 가능한 고객사 유저를 위한 열

![wait_queue_process](https://github.com/f-lab-edu/inqueue/assets/33423123/7ccea911-4490-448e-a1b7-1cc626d0f751)

# 3. 대기열 -> 작압열 이동 스케쥴러
![scheduler_process](https://github.com/f-lab-edu/inqueue/assets/33423123/61734e01-05fd-480e-a6cb-f50c3e723c34)
<br/>
![스케쥴러 동작](https://user-images.githubusercontent.com/33423123/233954695-c93a934d-af62-490e-ae5b-e3028b24e61c.png)