
|   Title   | Method  | Path                       | Authorization |
|:---------:|:-------:|----------------------------|:-------------:|
| 사용자 회원가입  | `POST`  | `/auth/signup`             |       X       |
|  사용자 로그인  | `POST`  | `/auth/login`              |       X       |
| 사용자 가입승인  | `POST`  | `/auth/approve`            |       X       |
| 게시물 목록 조회 |  `GET`  | `/posts`                   |       O       |
| 게시물 상세 조회 |  `GET`  | `/posts/{id}`              |       O       |
|  게시물 좋아요  | `PATCH` | `/posts/{id}/like/{type}`  |       O       |
|  게시물 공유   | `PATCH` | `/posts/{id}/share/{type}` |       O       |
|  게시물 통계   |  `GET`  | `/statistics`              |       O       |
