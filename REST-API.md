# API 목록

|   Title   | Method  | Path                       | Authorization |
|:---------:|:-------:|----------------------------|:-------------:|
| 사용자 회원가입  | `POST`  | `/auth/register`           |       X       |
|  사용자 로그인  | `POST`  | `/auth/login`              |       X       |
| 사용자 가입승인  | `POST`  | `/auth/approve`            |       X       |
| 게시물 목록 조회 |  `GET`  | `/posts`                   |       O       |
| 게시물 상세 조회 |  `GET`  | `/posts/{id}`              |       O       |
|  게시물 좋아요  | `PATCH` | `/posts/{id}/like/{type}`  |       O       |
|  게시물 공유   | `PATCH` | `/posts/{id}/share/{type}` |       O       |
|  게시물 통계   |  `GET`  | `/statistics`              |       O       |

# 개요

- 로그인 성공 이후의 `모든 API 요청`에는 Cookie 헤더로 `JWT`을 포함해서 요청합니다.

## 응답 형식

### 성공

- 데이터가 여러 개인 경우

```json
{
  "message": "성공 메세지",
  "data": [
    {},
    {}
  ]
}
```

- 데이터가 한 개인 경우

```json
{
  "message": "성공 메세지",
  "data": {}
}
```

- 데이터가 없을 경우

```json
{
  "message": "성공 메세지"
}
```

### 실패(예시)

```json
{
  "message": "실패 메세지",
  "error": "Conflict",
  "statusCode": 409
}
```

<br>

# 사용자

## 사용자 회원가입

- 회원 정보를 저장하고 인증 코드를 발급합니다.

### URL

```http request
POST /auth/register
```

### Request Body

| Name            |  Type  | Description | Required |
|-----------------|:------:|-------------|:--------:|
| username        | string | 사용자 ID      |    O     |
| password        | string | 사용자 비밀번호    |    O     |
| confirmPassword | string | 사용자 비밀번호 확인 |    O     |

### Success Response

```
HTTP/1.1 201 Created
Content-Type: application/json
{
  "message": "가입요청이 완료되었습니다.",
  "data": {
    "authCode": "123456"
  }
}
```

### Fail Response

- 이미 존재하는 `username`일 경우

```
HTTP/1.1 409 Conflict
Content-Type: application/json
{
  "message": "creator10은 이미 존재하는 계정입니다.",
  "error": "Conflict",
  "statusCode": 409
}
```

- 유효하지 않은 `email` 형식인 경우

```
HTTP/1.1 400 Bad Request
Content-Type: application/json
{
  "message": [
    "email must be an email"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```

- `password`가 10자 미만일 경우

```
HTTP/1.1 400 Bad Request
Content-Type: application/json
{
  "message": [
    "password must be longer than or equal to 10 characters"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```

- `password`를 숫자, 문자, 특수문자 중 2가지 미만을 사용했을 경우

```
HTTP/1.1 400 Bad Request
Content-Type: application/json
{
  "message": "비밀번호는 숫자, 문자, 특수문자 중 2가지 이상을 포함해야하 합니다.",
  "error": "Bad Request",
  "statusCode": 400
}
```

- `password`에 3회 이상 연속되는 문자 사용하는 경우

```
HTTP/1.1 400 Bad Request
Content-Type: application/json
{
  "message": "비밀번호는 3회 이상 연속되는 문자 사용은 불가능합니다.",
  "error": "Bad Request",
  "statusCode": 400
}
```

- `password`와 `confirmPassword`이 일치하지 않을 경우

```
HTTP/1.1 409 Conflict
Content-Type: application/json
{
  "message": "비밀번호와 비밀번호 확인이 일치하지 않습니다.",
  "error": "Conflict",
  "statusCode": 409
}
```

## 사용자 가입승인

- `이메일`과 `인증코드`로 임시 회원가입한 사용자를 `승인`합니다.

### URL

```http request
POST /auth/approve
```

### Request Body

| Name     |  Type  | Description | Required |
|----------|:------:|-------------|:--------:|
| email    | string | 사용자 이메일     |    O     |
| authCode | string | 이메일 인증코드    |    O     |

### Success Response

```
HTTP/1.1 200 OK
Content-Type: application/json
{
  "message": "가입 승인되었습니다.",
  "data": {
      "username": "test21"
  }
}
```

### Fail Response

```
HTTP/1.1 401 Unauthorized
Content-Type: application/json
{
  "message": "유효하지 않은 인증코드입니다."
  "error": "Unauthorized",
  "statusCode": 401
}
```

## 사용자 로그인

- `계정명`와 `비밀번호`로 로그인 요청 성공시 `Set-Cookie` 헤더를 통해 `JWT` 를 `반환`합니다.

### URL

```http request
POST /auth/sign-in
```

### Request Body

| Name     |  Type  | Description | Required |
|----------|:------:|-------------|:--------:|
| username | string | 사용자 ID      |    O     |
| password | string | 사용자 비밀번호    |    O     |

### Success Response

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  message: '로그인 성공',
  data: {
    "id": 1
    "username": "team_e",
    "email": "team_e@gmail.com",
  }
}
```

### Fail Response

- `password`가 일치하지 않은 경우

```
HTTP/1.1 401 Unauthorized
Content-Type: application/json
{
  "message": "비밀번호가 일치하지 않습니다.",
  "error": "Unauthorized",
  "statusCode": 401
}
```

- 존재하지 않는 `username`일 경우

```
HTTP/1.1 401 Unauthorized
Content-Type: application/json
{
  "message": "존재하지 않는 계정입니다.",
  "error": "Unauthorized",
  "statusCode": 401
}
```

# 게시물

## 게시물 목록 조회

- `게시물 목록`을 `조회`합니다.

### URL

```http request
GET /posts
```

### Query Parameters

| Name      | Description | Required |
|-----------|-------------|:--------:|
| hashtag   | 해시태그        |    X     |
| type      | SNS 종류      |    X     |
| orderBy   | 정렬 종류       |    X     |
| order     | 정렬 방식       |    X     |
| searchBy  | 검색 종류       |    X     |
| search    | 검색 키워드      |    X     |
| pageCount | 페이지 당 개수    |    X     |
| page      | 페이지         |    X     |

### Success Response

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  "message": "게시물 목록 조회에 성공하였습니다.",
  "data": [{
    "id": 2,
    "type": "Facebook",
    "title": "톰이",
    "content": "야옹",
    "viewCount": 0,
    "likeCount": 0,
    "shareCount": 2,
    "createdAt": "2023-10-26T06:38:10.908Z",
    "updatedAt": "2023-10-27T12:13:03.862Z"
  }]
}
```

## 게시물 상세 조회

- 하나의 `게시물에 대한 상세 정보`를 전부 가져오고 게시물에 연결된 `해시태그`까지 불러옵니다.

### URL

```http request
GET /posts/:id
```

### Success Response

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  "success": true,
  "data": {
    "id": 1,
    "type": "threads",
    "title": "요즘 풋살이 재밌던데",
    "content": "야외 풋살장에서 뛰면 공기도 좋고 운동도 되고 일석이조야",
    "viewCount": 3,
    "likeCount": 0,
    "shareCount": 8,
    "createdAt": "2023-10-29T02:25:07.000Z",
    "updatedAt": "2023-10-29T09:03:56.000Z",
    "hashtags": [
      {
        "id": 4,
        "hashtag": "퇴근후",
        "createdAt": "2023-10-29T02:26:10.000Z"
      },
      {
        "id": 5,
        "hashtag": "풋살",
        "createdAt": "2023-10-29T02:26:13.000Z"
      }
    ]
  }
}
```

### Fail Response

- **해당 `id`의 게시물이 존재하지 않음**

```
HTTP/1.1 404 NOT FOUND
Content-Type: application/json
{
  "statusCode": 404,
  "message": "게시물을 찾을 수 없습니다."
}
```

## 게시물 좋아요

- 게시물 `id`에 해당하는 `게시물`을 가져옵니다.
- `type` 값에 따라 특정 `SNS`을 조회합니다.

### URL

```http request
GET /posts/:id/like/:type
```

### Path Variables

| Name | Description                                               | Required |
|------|-----------------------------------------------------------|:--------:|
| id   | 게시물 `DB Id`                                               |    O     |
| type | SNS 종류<br>(`instagram`, `twitter`, `facebook`, `threads`) |    O     |

### Success Response

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  "message": "게시물 좋아요에 성공하였습니다.",
  "data": {
    "id": 1,
    "type": "threads"
  }
}
```

## 게시물 공유하기

- 게시물 `id`에 대한 외부 SNS 공유하기 API를 호출하고, `공유 횟수`를 증가시킵니다.

### URL

```http request
PATCH /posts/:id/share/:type
```

### Path Variables

| Name | Description                                               | Required |
|------|-----------------------------------------------------------|:--------:|
| id   | 게시물 `DB Id`                                               |    X     |
| type | SNS 종류<br>(`instagram`, `twitter`, `facebook`, `threads`) |    X     |

### Success Response

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  "message": "게시물 공유에 성공하였습니다.",
  "data": {
    "id": 1,
    "type": "threads"
  }
}
```

### Fail Response

- `id` && `type` 조건에 부합하지 않을 경우

```
HTTP/1.1 404 NOT FOUND
Content-Type: application/json

{
  "statusCode": 404,
  "message": "게시물을 찾을 수 없습니다."
}
```

- PostType에 존재하지 않는 `type`이 넘어올 경우

```
HTTP/1.1 404 NOT FOUND
Content-Type: application/json

{
  "statusCode": 404,
  "message": "타입을 찾을 수 없습니다."
}
```

## 게시물 통계

* 일자별과 시간별로 특정 해시태그의 게시물 통계를 조회한다.

### URL

```http request
GET /statistics
```

### Query Parameters

| Name    | Description                                                                      | Required |
|---------|----------------------------------------------------------------------------------|:--------:|
| hashtag | 해시태그                                                                             |    X     |
| value   | 통계 항목<br> - `count`  <br>- `view_count` <br> - `like_count` <br> - `share_count` |    X     |
| type    | `date`, `hour`                                                                   |    X     |
| start   | 시작일/시작시간                                                                         |    X     |
| end     | 종료일/종료시간                                                                         |    X     |

### Success Response

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  message: 일자별 통계 조회에 성공하였습니다.,
  data: {
    '2023-09-02': 0,
    '2023-09-03': 0,
    '2023-09-04': 0,
  }
}
```

```
HTTP/1.1 200 OK
Set-Cookie: accessToken={JWT_TOKEN}
Content-Type: application/json
{
  message: 시간별 통계 조회에 성공하였습니다.,
  data: '2023-10-25': {
    '1': 0,
    '2': 0,
    '3': 0,
  }
}
```

### Fail Response

- 조회 가능한 일자 및 시간이 지났을 경우

```
HTTP/1.1 422 Unprocessable Entity
{
  "message": "최대 조회 가능한 날짜는 30일입니다." / "최대 조회 가능한 시간은 일주일(168시간)입니다.",
  "error": "Unprocessable Entity",
  "statusCode": 422
}
```