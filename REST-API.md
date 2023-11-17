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

- 로그인 성공 이후의 요청에는 Cookie 헤더로 JWT를 포함해서 요청합니다.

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

- 회원 정보를 저장하고 인증 코드를 발급한다.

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

- `이메일`과 `인증코드`로 임시 회원가입한 사용자를 `승인`한다.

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
  "message": "가입 승인되었습니다."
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

- `계정명`, `비밀번호`를 통해 `JWT Token`을 발급받은 후 `로그인`한다.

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
  "message": "로그인 성공",
  "data": {
    "id": 1,
    "username": "test11"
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
