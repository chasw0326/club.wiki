## Index

1. [API 공통 사항](#0-api-공통-사항)
    - [페이징 처리](#페이징-처리)

| 대분류   | 기능                          | method | URI                                  |
|----------|-------------------------------|--------|--------------------------------------|
| User     | [회원가입](#1-1-회원가입)                      | POST   | /auth/signup                         |
|          | [로그인](#1-2-로그인)                        | POST   | /api/auth/logout                     |
|          | [사용자의 가입 동아리 조회](#1-3-사용자의-가입-동아리-조회)     | GET    | /api/users/joined-club               |
|          | [사용자의 가입신청 동아리 조회](#1-4-사용자의-가입신청-동아리-조회) | GET    | /api/users/not-joined-club           |
|          | [사용자의 정보 조회](#1-5-사용자의-정보-조회)            | GET    | /api/user                            |
|          | [사용자의 정보 수정](#1-6-사용자의-정보-수정)            | PUT    | /api/user                            |
|          | [사용자의 내 정보 화면](#1-7-사용자의-내-정보-화면)         | GET    | /api/user/password                   |
|          | [사용자의 비밀번호 변경](#1-8-사용자의-비밀번호-변경)        | POST   | /api/user/password                   |
|          | [사용자가 작성한 글 목록](#1-9-사용자가-작성한-글-목록)       | GET    | /api/user/posts                      |
|          | [사용자가 작성한 댓글목록](#1-10-사용자가-작성한-댓글목록)      | GET    | /api/user/comments                   |
|          | [사용자 이미지 수정](#1-11-사용자-이미지-수정)            | PUT    | /api/user/image            |
| Category | [카테고리 목록 조회](#2-1-카테고리-목록-조회)            | GET    | /api/category                        |
|          | [카테고리 조회](#2-2-카테고리-조회)                 | GET    | /api/category/{id}                   |
|          | [카테고리 생성](#2-3-카테고리-생성)                 | POST   | /api/category                        |
|          | [카테고리 수정](#2-4-카테고리-수정)                 | PUT    | /api/category/{id}                   |
|          | [카테고리 삭제](#2-5-카테고리-삭제)                 | DELETE | /api/category/{id}                   |
| Club     | [동아리 조회](#3-1-동아리-조회)                   | GET    | /api/clubs                           |
|          | [동아리 상세정보 조회](#3-2-동아리-상세정보-조회)          | GET    | /api/clubs/{clubId}                  |
|          | [동아리 생성](#3-3-동아리-생성)                   | POST   | /api/clubs                           |
|          | [동아리 정보 수정](#3-4-동아리-정보-수정)              | PUT    | /api/clubs/{clubId}                  |
|          | [동아리 이미지 수정](#3-5-동아리-이미지-수정)            | PUT    | /api/clubs/image/{clubId}            |
|          | [동아리 삭제](#3-6-동아리-삭제)                   | DELETE | /api/clubs/{clubId}                  |
|          | [동아리 가입자 목록 조회](#3-7-동아리-가입자-목록-조회)       | GET    | /api/clubs/{clubId}/member           |
|          | [동아리 가입 신청자 목록 조회](#3-8-동아리-가입-신청자-목록-조회)  | GET    | /api/clubs/{clubId}/non-member       |
|          | [동아리 가입 신청](#3-9-동아리-가입-신청)              | POST   | /api/clubs/{clubId}/member           |
|          | [동아리 탈퇴](#3-10-동아리-탈퇴)                   | DELETE | /api/clubs/{clubId}/member           |
|          | [동아리 강퇴](#3-11-동아리-강퇴)                   | DELETE | /api/clubs/{clubId}/member/{userId}  |
|          | [가입신청 승인](#3-12-가입신청-승인)                 | PUT    | /api/clubs/{clubId}/join-approval/{userId}  |
|          | [동아리 멤버로 변경](#3-13-동아리-멤버로-변경)                 | PUT    | /api/clubs/{clubId}/member/{userId}  |
|          | [동아리 운영진으로 변경](#3-14-동아리-운영진으로-변경)        | PUT    | /api/clubs/{clubId}/manager/{userId} |
|          | [동아리 마스터 변경](#3-15-동아리-마스터-변경)            | PUT    | /api/clubs/{clubId}/master/{userId}  |
|          | [동아리 마스터인지 확인](#3-16-동아리-마스터인지-확인)                 | GET    | /api/clubs/{clubId}/is-master  |
|          | [동아리 운영진인지 확인](#3-17-동아리-운영진인지-확인)        | GET    | /api/clubs/{clubId}/is-manager |
|          | [동아리 회원인지 확인](#3-18-동아리-회원인지-확인)            | GET    | /api/clubs/{clubId}/is-member  |
| Post     | [동아리 게시판 글 작성](#4-1-동아리-게시판-글-작성)         | POST   | /api/post                            |
|          | [동아리 글 조회](#4-2-동아리-글-조회)                | GET    | /api/post                            |
|          | [동아리 글 수정](#4-3-동아리-글-수정)                | PUT    | /api/post/{postId}                   |
|          | [동아리 글 삭제](#4-4-동아리-글-삭제)                | DELETE | /api/post/{postId}                   |
| Comment  | [댓글 가져오기](#5-1-댓글-가져오기)                 | GET    | /api/comment                         |
|          | [댓글 수정](#5-2-댓글-수정)                     | PUT    | /api/comment/{commentId}             |
|          | [댓글 작성](#5-3-댓글-작성)                     | POST   | /api/comment                         |
|          | [댓글 삭제](#5-4-댓글-삭제)                     | DELETE | /api/comment/{commentId}             |

---

# 0. API 공통 사항

## 페이징 처리

- 페이징 옵션이 필요한 경우 `page`, `size`를 추가 Query paramter로 전달한다.

#### Request 예시

- `/api/clubs?page=2&size=2`

#### 페이징 처리가 되어 있는 API

- [1-3. 사용자의 가입 동아리 조회](#1-3-사용자의-가입-동아리-조회)
- [1-4. 사용자의 가입신청 동아리 조회](#1-4-사용자의-가입신청-동아리-조회)
- [1-9. 사용자가 작성한 글 목록](#1-9-사용자가-작성한-글-목록)
- [1-10. 사용자가 작성한 댓글목록](#1-10-사용자가-작성한-댓글목록)
- [3-1. 동아리 조회](#3-1-동아리-조회)
- [3-7. 동아리 가입자 목록 조회](#3-7-동아리-가입자-목록-조회)
- [3-8. 동아리 가입 신청자 목록 조회](#3-8-동아리-가입-신청자-목록-조회)
- [4-2. 동아리 글 조회](#4-2-동아리-글-조회)

# 1. User 

## 1-1. 회원가입

- 회원가입

### URL

- `POST /auth/signup`

### Request

| param        | type | required | description                 |
|--------------|------|----------|-----------------------------|
| email        | body | true     | 이메일                       |
| password     | body | true     | 비밀번호(영소문자, 대문자, 특수문자, 숫자 포함 8~20글자 |
| name         | body | true     | 이름                 |
| nickname     | body | true     | 닉네임 (영어랑 숫자 혼합|
| university   | body | true     | 대학교          |
| introduction | body | true     | 자기소개          |

#### Request 예시

```json
{
    "email": "testing@gmail.com",
    "password": "abcABC123!@#",
    "name": "홍길동",
    "nickname": "testNickname",
    "university": "한국대학교",
    "introduction": "안녕하세요"
}
```

#### Response 예시

- 성공(200)

- 실패(409)
```json
{
   "message": "Email already exists input:{email}"
}
```
## 1-2. 로그인

- 사용자의 정보로 로그인한다.

## URL

- `POST /auth/signin`

### Request 예시

```json
{
    "email": "testing@gmail.com",
    "password": "abcABC123!@#"
}
```

### Response 예시

```text
eyJhbGciOiJIUzI1NiJ9.eyJpYXQiOjE2NDg1NDA3NjYsImV4cCI6MTY1MTEzMjc2Niwic3ViIjoiMzI5QG5hdmVyLmNvbSJ9.nN_yyOcOwLncc-OHPMRBXdngtTHaOdEJulG5_HHKRq0
```
- localStorage에 담아서 다음 요청보터 Authorization에 Bearer Token으로 보내주세요.

```code
const accessToken = localStorage.getItem("ACCESS_TOKEN");
  if (accessToken && accessToken !== null) {
    headers.append("Authorization", "Bearer " + accessToken);
  }
```

- 실패(403)
```json
   "message" : "아이디나 비밀번호를 확인하세요."
```
---

## 1-3. 사용자의 가입 동아리 조회

- 사용자가 가입한 동아리 목록을 반환한다.
- `페이징 옵션 O`

### URL

- `GET /api/users/joined-club`

### Request

- None

### Response

- 성공(200)

```json
[
    {
        "id": 6,
        "name": "체육1",
        "address": "A동",
        "university": "서울사이버대학교",
        "description": "체육 동아리입니다.",
        "imageUrl": "",
        "category": 6
    },
    {
        "id": 5,
        "name": "어학1",
        "address": "A동",
        "university": "서울사이버대학교",
        "description": "어학 동아리입니다.",
        "imageUrl": "",
        "category": 5
    },
    {
        "id": 3,
        "name": "학술/교양1",
        "address": "A동",
        "university": "서울사이버대학교",
        "description": "학술/교양 동아리입니다.",
        "imageUrl": "",
        "category": 3
    },
    {
        "id": 1,
        "name": "문화/예술/공연1",
        "address": "A동",
        "university": "서울사이버대학교",
        "description": "문화/예술/공연 동아리입니다.",
        "imageUrl": "",
        "category": 1
    }
]
```

---

## 1-4. 사용자의 가입신청 동아리 조회

- 가입신청을 했지만 가입이 완료되지 않은 동아리 목록을 반환한다.
- `페이징 옵션 O`

### URL

- `GET /api/users/not-joined-club`

### Request

- None

### Response

- 성공(200)

```json
[
    {
        "id": 2,
        "name": "봉사/사회활동1",
        "address": "A동",
        "university": "서울사이버대학교",
        "description": "봉사/사회활동 동아리입니다.",
        "imageUrl": "",
        "category": 2
    },
    {
        "id": 4,
        "name": "창업/취업1",
        "address": "A동",
        "university": "서울사이버대학교",
        "description": "창업/취업 동아리입니다.",
        "imageUrl": "",
        "category": 4
    }
]
```

---

## 1-5. 사용자의 정보 조회

- 회원변경화면에 보내줄 정보들

### URL

- `GET /api/user`

### Request

- None

### Response

- 성공(200)

```json

{
    "email": "testing@naver.com",
    "name": "홍길동",
    "nickname": "testNickname",
    "introduction": "안녕하세요",
    "university": "한국대학교"
}

```
- email은 바꿀수 없게 ReadOnly로 처리해주세요

---

## 1-6. 사용자의 정보 수정

- 회원변경화면에 보내줄 정보들

### URL

- `PUT /api/user/`

### Request

| param        | type | required | description                 |
|--------------|------|----------|-----------------------------|
| name         | body | true     | 이름                 |
| nickname     | body | true     | 닉네임 (영어랑 숫자 혼합|
| university   | body | true     | 대학교          |
| introduction | body | true     | 자기소개          |

```json

{
    "name": "홍길동",
    "nickname": "updatedNickname",
    "introduction": "안녕하세요",
    "university": "한국대학교"
}

```

### Response

- 성공(200)

---

## 1-7. 사용자의 내 정보 화면

- 내 정보 화면에 보내줄 사진경로와 username

### URL

- `GET /api/user/password`

### Request

- None

### Response

- 성공(200)

```json
[
    {
        "nickname": "updatedNickname",
        "profileUrl": "UrlPath"
    }
]
```

---

## 1-8. 사용자의 비밀번호 변경

- 비밀번호를 변경한다.

### URL

- `POST /api/user/password`

### Request

```json
    {
        "oldPw": "abcABC123!@#",
        "newPw": "ABCabc123!@#",
        "checkPw": "ABCabc123!@#",
    }
```

### Response

- 성공(200)

- 실패(404)(이전 비밀번호와 다를때)
```json
{
   "message": "이전 비밀번호와 다릅니다."
}
```
- 실패(404)(확인 비밀번호와 새 비밀번호가 다를때)
```json
{
   "message": "확인 비밀번호가 새 비밀번호와 다릅니다."
}
```
---

## 1-9. 사용자가 작성한 글 목록

- 사용자가 작성한 글 목록을 가져온다.

### URL

- `GET /api/user/posts`

### Request

- none

### Response

- 성공(200)


```json
[
    {
        "profileUrl": null,
        "nickname": "updatedNickname",
        "title": "제목4",
        "content": "내용4",
        "createdAt": "2022-03-29T18:21:05.026716",
        "commentCnt": 0
    },
    {
        "profileUrl": null,
        "nickname": "updatedNickname",
        "title": "제목4",
        "content": "내용4",
        "createdAt": "2022-03-29T18:21:04.579879",
        "commentCnt": 2
    },
    {
        "profileUrl": null,
        "nickname": "updatedNickname",
        "title": "제목4",
        "content": "내용4",
        "createdAt": "2022-03-29T18:21:03.917011",
        "commentCnt": 2
    },
    {
        "profileUrl": null,
        "nickname": "updatedNickname",
        "title": "제목2",
        "content": "내용2",
        "createdAt": "2022-03-29T18:18:55.394366",
        "commentCnt": 0
    },
    {
        "profileUrl": null,
        "nickname": "updatedNickname",
        "title": "제목2",
        "content": "내용2",
        "createdAt": "2022-03-29T18:18:54.838808",
        "commentCnt": 0
    },
    {
        "profileUrl": null,
        "nickname": "updatedNickname",
        "title": "제목2",
        "content": "내용2",
        "createdAt": "2022-03-29T18:18:54.313126",
        "commentCnt": 0
    },
    {
        "profileUrl": null,
        "nickname": "updatedNickname",
        "title": "제목",
        "content": "내용",
        "createdAt": "2022-03-29T18:16:53.011841",
        "commentCnt": 0
    },
    {
        "profileUrl": null,
        "nickname": "updatedNickname",
        "title": "제목",
        "content": "내용",
        "createdAt": "2022-03-29T18:16:52.695686",
        "commentCnt": 0
    },
    {
        "profileUrl": null,
        "nickname": "updatedNickname",
        "title": "제목",
        "content": "내용",
        "createdAt": "2022-03-29T18:16:52.504197",
        "commentCnt": 0
    },
    {
        "profileUrl": null,
        "nickname": "updatedNickname",
        "title": "제목",
        "content": "내용",
        "createdAt": "2022-03-29T18:16:52.229366",
        "commentCnt": 0
    }
]
```

---
## 1-10. 사용자가 작성한 댓글목록

- 사용자가 작성한 댓글 목록을 가져온다.

### URL

- `GET /api/user/comments`

### Request

- none

### Response

- 성공(200)


```json
[
    {
        "postId": 4,
        "postTitle" : "4번 제목",
        "postContent" : "4번내용",
        "commentData": {
            "commentId": 16,
            "profileUrl": null,
            "nickname": "updatedNickname",
            "content": "댓글",
            "createdAt": "2022-03-29T18:27:15.929547"
        }
    },
    {
        "postId": 2,
        "postTitle" : "2번 제목",
        "postContent" : "2번내용",
        "commentData": {
            "commentId": 15,
            "profileUrl": null,
            "nickname": "updatedNickname",
            "content": "댓글",
            "createdAt": "2022-03-29T18:27:13.390888"
        }
    },
    {
        "postId": 2,
        "postTitle" : "2번 제목",
        "postContent" : "2번내용",
        "commentData": {
            "commentId": 14,
            "profileUrl": null,
            "nickname": "updatedNickname",
            "content": "댓글",
            "createdAt": "2022-03-29T18:27:12.683706"
        }
    },
    {
        "postId": 1,
        "postTitle" : "1번 제목",
        "postContent" : "1번내용",
        "commentData": {
            "commentId": 13,
            "profileUrl": null,
            "nickname": "updatedNickname",
            "content": "댓글",
            "createdAt": "2022-03-29T18:27:09.955405"
        }
    }
]
```
## 1-11. 사용자 이미지 수정

- 사용자 이미지 정보를 수정할 수 있다.

### URL

- `PUT /api/user/image`

### Request

- Content-type: `image/png`, `image/jpeg`, `image/jpg` 등 `image/**`만 지원

| param       | type      | required | description                 |
|-------------|-----------|----------|-----------------------------|
| profileImage   | image     | true     | 사용자 프로필 이미지          |

### Request 예시
![image](https://user-images.githubusercontent.com/99577463/170206490-bdd0b63d-4350-47a1-8df0-6d1ccfc1fc32.png)

### Response

- 성공(200)

- 실패(400)
   - 사이즈 초과
```json
{
    "message": "Maximum upload size exceeded; nested exception is java.lang.IllegalStateException: org.apache.tomcat.util.http.fileupload.impl.FileSizeLimitExceededException: The field profileImage exceeds its maximum permitted size of 1048576 bytes."
}
```

- 실패(400)
  - 이미지 파일형식이 아닌 다른 파일을 업로드한 경우

```json
{
    "message": "이미지 파일 형식만 업로드 할 수 있습니다."
}
```

- 실패(400)
  - 서버에서 파일을 읽는 데 실패한 경우 

```json
{
    "message": "일시적인 에러가 발생했습니다. 반복적으로 에러 발생 시 관리자에게 문의해주세요."
}
```

---



# 2. Category

## 2-1. 카테고리 목록 조회

- 동아리 카테고리 목록을 반환한다.

### URL

- `GET /api/category`

### Request

- None

### Response

- 성공(200)

```json
[
    {
        "id": 1,
        "name": "문화/예술/공연",
        "description": "문화/예술/공연 관련 동아리입니다."
    },
    {
        "id": 2,
        "name": "봉사/사회활동",
        "description": "봉사/사회활동 관련 동아리입니다."
    },
    {
        "id": 3,
        "name": "학술/교양",
        "description": "학술/교양 관련 동아리입니다."
    },
    {
        "id": 4,
        "name": "창업/취업",
        "description": "창업/취업 관련 동아리입니다."
    },
    {
        "id": 5,
        "name": "어학",
        "description": "어학 관련 동아리입니다."
    },
    {
        "id": 6,
        "name": "체육",
        "description": "체육 관련 동아리입니다."
    },
    {
        "id": 7,
        "name": "친목",
        "description": "친목 관련 동아리입니다."
    }
]
```
 
---

## 2-2. 카테고리 조회

- id에 해당하는 동아리 카테고리를 반환한다.

### URL

- `GET /api/category/{id}`

### Request

- None

### Response

- 성공(200)

```json
{
    "id": 1,
    "name": "문화/예술/공연",
    "description": "문화/예술/공연 관련 동아리입니다."
}
```

- 실패(400), 존재하지 않는 id인 경우

```json
{
    "message": "존재하지 않는 id 입니다."
}
```

---

## 2-3. 카테고리 생성

- 동아리 카테고리를 생성할 수 있다.

### URL

- `POST /api/category`

### Request

| param       | type | required | description   |
|-------------|------|----------|---------------|
| name        | body | true     | 카테고리명    |
| description | body | true     | 카테고리 설명 |

#### Request 예시

```json
{
    "name": "프로그래밍",
    "description": "프로그래밍 관련 동아리입니다."
}
```

### Response

- 성공(200)

```json
{
    "id": 8,
    "name": "프로그래밍",
    "description": "프로그래밍 관련 동아리입니다."
}
```

- 실패(400), required true 필드가 없는 경우

```json
{
    "message": {
        "exception": "MethodArgumentNotValidException",
        "errors": {
            "name": "비어 있을 수 없습니다",
            "description": "비어 있을 수 없습니다"
        }
    }
}
```

---

## 2-4. 카테고리 수정

- 동아리 카테고리를 수정할 수 있다.

### URL

- `PUT /api/category/{id}`

### Request

| param       | type | required | description   |
|-------------|------|----------|---------------|
| name        | body | true     | 카테고리명    |
| description | body | true     | 카테고리 설명 |

#### Request 예시

```json
{
    "name": "코딩",
    "description": "코딩 관련 동아리입니다."
}
```

### Response

- 성공(200)

```json
{
    "id": 8,
    "name": "코딩",
    "description": "코딩 관련 동아리입니다."
}
```

- 실패(400), required true 필드가 없는 경우

```json
{
    "message": {
        "exception": "MethodArgumentNotValidException",
        "errors": {
            "name": "비어 있을 수 없습니다",
            "description": "비어 있을 수 없습니다"
        }
    }
}
```

- 실패(400), 존재하지 않는 id인 경우

```json
{
    "message": "존재하지 않는 id 입니다."
}
```

---

## 2-5. 카테고리 삭제

- 동아리 카테고리를 지울 수 있다.

### URL

- `DELETE /api/category/{id}`

### Request

- None

### Response

- 성공(200)

```
```

- 실패(400), 존재하지 않는 id인 경우

```json
{
    "message": "삭제하려는 id값이 존재하지 않습니다."
}
```

---

# 3. Club 

## 3-1. 동아리 조회

- 사용자가 등록한 대학교와 같은 대학교에 있는 동아리 목록을 반환한다.
- `페이징 옵션 O` (기본 페이징 사이즈 5)

### URL

- `GET /api/clubs`
- `GET /api/clubs?name=어학`
- `GET /api/clubs?category=3`
- `GET /api/clubs?category=1,2,3`
- `GET /api/clubs?name=어학&category=5`
- `GET /api/clubs?name=어학&category=1,2,5`

### Request

| param    | type         | required | description                                         |
|----------|--------------|----------|-----------------------------------------------------|
| name     | query string | false    | 동아리명                                            |
| category | query string | false    | 카테고리 id(ex.1,2,3,4,5)                         |
|          |              |          | e.g. 카테고리 1건 조회 시 - category=1              |
|          |              |          | e.g. 카테고리 2건 이상 조회 시 - category=1,2,3,4,5 |

### Response

- 성공(200)

```json
[
    {
        "id": 6,
        "name": "체육1",
        "address": "A동",
        "university": "서울사이버대학교",
        "description": "체육 동아리입니다.",
        "imageUrl": null,
        "category": 6,
        "clubMembers": 4
    },
    {
        "id": 5,
        "name": "어학1",
        "address": "A동",
        "university": "서울사이버대학교",
        "description": "어학 동아리입니다.",
        "imageUrl": null,
        "category": 5,
        "clubMembers": 1
    },
    {
        "id": 4,
        "name": "창업/취업1",
        "address": "A동",
        "university": "서울사이버대학교",
        "description": "창업/취업 동아리입니다.",
        "imageUrl": null,
        "category": 4,
        "clubMembers": 1
    }
]
```

---

## 3-2. 동아리 상세정보 조회

- 동아리 상세 정보를 반환한다.
  - 동아리 멤버(members) 정보는 마스터, 운영진만 포함해서 최대 10명까지만 보여줌

### URL

- `GET /api/clubs/{clubId}`

### Request

- None

### Response

- 성공(200)

```json
{
    "id": 1,
    "name": "문화/예술/공연1",
    "address": "A동",
    "university": "서울사이버대학교",
    "description": "문화/예술/공연 동아리입니다.",
    "imageUrl": null,
    "category": "문화/예술/공연",
    "members": [
        {
            "joinState": "관리자",
            "name": "test"
        },
        {
            "joinState": "운영진",
            "name": "test13"
        },
        {
            "joinState": "운영진",
            "name": "test11"
        }
    ]
}
```

- 실패(400), 존재하지 않는 id인 경우

```json
{
    "message": "존재하지 않는 클럽입니다."
}
```

---

## 3-3. 동아리 생성

- 동아리를 생성할 수 있다.

### URL

- `POST /api/clubs`

### Request

| param       | type | required | description                 |
|-------------|------|----------|-----------------------------|
| name        | body | true     | 동아리명                    |
| address     | body | true     | 대학교 내 동아리 위치       |
| description | body | true     | 동아리 소개                 |
| category    | body | true     | 카테고리 id(ex.1,2,3,4,5) |

#### Request 예시

```json
{
    "name": "뮤지컬 관람 동아리",
    "address": "A동",
    "description": "뮤지컬을 주로 관람하는 동아리입니다.",
    "category": 1
}
```

### Response

- 성공(200)

```json
{
    "id": 22,
    "name": "뮤지컬 관람 동아리",
    "address": "A동",
    "university": "서울사이버대학교",
    "description": "뮤지컬을 주로 관람하는 동아리입니다.",
    "imageUrl": "",
    "category": 1
}
```

- 실패(400), required true 필드가 없는 경우

```json
{
    "message": {
        "exception": "MethodArgumentNotValidException",
        "errors": {
            "address": "address 필드에는 빈 값이 허용되지 않습니다.",
            "name": "name 필드에는 빈 값이 허용되지 않습니다.",
            "description": "description 필드에는 빈 값이 허용되지 않습니다.",
            "category": "category 필드에는 빈 값이 허용되지 않습니다."
        }
    }
}
```

- 실패(400), 유효성 검사를 통과하지 못한 경우

```json
{
    "message": "Validation failed for classes [com.example.club_project.domain.Club] during persist time for groups [javax.validation.groups.Default, ]\nList of constraint violations:[\n\tConstraintViolationImpl{interpolatedMessage='사이즈를 확인하세요.', propertyPath=name, rootBeanClass=class com.example.club_project.domain.Club, messageTemplate='사이즈를 확인하세요.'}\n]"
}
```

- 실패(409, Conflict), 이미 존재하는 클럽인 경우(동아리 명, 대학교 동일)

```json
{
    "message": "이미 존재하는 클럽입니다"
}
```

---

## 3-4. 동아리 정보 수정

- 동아리 정보를 수정할 수 있다.

#### 제약사항

- 동아리 마스터 권한인 사용자만 사용가능

### URL

- `PUT /api/clubs/{clubId}`

### Request

| param       | type | required | description                 |
|-------------|------|----------|-----------------------------|
| name        | body | true    | 동아리명                    |
| address     | body | true    | 대학교 내 동아리 위치       |
| description | body | true    | 동아리 소개                 |
| category    | body | true    | 카테고리 id(ex.1,2,3,4,5) |

#### Request 예시

```json
{
    "name": "문화/예술/공연",
    "address": "B동",
    "description": "동아리 수정 테스트입니다.",
    "category": 3
}
```

### Response

- 성공(200)

```json
{
    "id": 1,
    "name": "문화/예술/공연",
    "address": "B동",
    "university": "서울사이버대학교",
    "description": "동아리 수정 테스트입니다.",
    "imageUrl": "",
    "category": 3
}
```

- 실패(400), required true 필드가 없는 경우

```json
{
    "message": {
        "exception": "MethodArgumentNotValidException",
        "errors": {
            "address": "비어 있을 수 없습니다",
            "name": "비어 있을 수 없습니다",
            "description": "비어 있을 수 없습니다",
            "category": "널이어서는 안됩니다"
        }
    }
}
```

- 실패(403)

```json
{
   "message": "동아리 수정 권한이 없습니다."
}
```

---

## 3-5. 동아리 이미지 수정

- 동아리 이미지 정보를 수정할 수 있다.

#### 제약사항

- 동아리 마스터 권한인 사용자만 사용가능

### URL

- `PUT /api/clubs/image/{clubId}`

### Request

- Content-type: `image/png`, `image/jpeg`, `image/jpg` 등 `image/**`만 지원

| param       | type      | required | description                 |
|-------------|-----------|----------|-----------------------------|
| clubImage   | image     | true     | 동아리 대표 이미지          |

#### Request 예시

<img width="1254" alt="스크린샷 2022-04-15 오후 4 08 28" src="https://user-images.githubusercontent.com/75410527/163537327-353376ba-3dfb-469c-abd6-54274a720a12.png">

### Response

- 성공(200)

```json
```

- 실패(400)
  - 이미지 파일형식이 아닌 다른 파일을 업로드한 경우

```json
{
    "message": "이미지 파일 형식만 업로드 할 수 있습니다."
}
```

- 실패(400)
  - 서버에서 파일을 읽는 데 실패한 경우 

```json
{
    "message": "일시적인 에러가 발생했습니다. 반복적으로 에러 발생 시 관리자에게 문의해주세요."
}
```

- 실패(403)

```json
{
   "message": "동아리 이미지 수정 권한이 없습니다."
}
```

---

## 3-6. 동아리 삭제

- 동아리를 삭제할 수 있다.

#### 제약사항

- 동아리 마스터 권한인 사용자만 사용가능

### URL

- `DELETE /api/clubs/{clubId}`

### Request

- None

### Response

- 성공(200)

```json
```

- 실패(403)

```json
{
   "message": "동아리 삭제 권한이 없습니다."
}
```

---

## 3-7. 동아리 가입자 목록 조회

- 클럽에 가입한 사용자 목록을 반환한다.
- `페이징 옵션 O`

#### 제약사항

- 동아리 멤버/운영진/마스터 권한인 사용자만 사용가능

### URL

- `GET /api/clubs/{clubId}/member`

### Request

- None

### Response

- 성공(200)

```json
[
    {
        "userId": 1,
        "email": "test@gmail.com",
        "name": "test",
        "nickname": "testNickname",
        "profileUrl": null,
        "clubId": 1,
        "joinStateCode": 1
    },
    {
        "userId": 3,
        "email": "test2@gmail.com",
        "name": "테스트2",
        "nickname": "테스트닉네임",
        "profileUrl": null,
        "clubId": 6,
        "joinStateCode": 2
    },
    {
        "userId": 2,
        "email": "test1@gmail.com",
        "name": "테스트1",
        "nickname": "테스트닉네임",
        "profileUrl": null,
        "clubId": 6,
        "joinStateCode": 3
    },
    {
        "userId": 1,
        "email": "test@gmail.com",
        "name": "테스트",
        "nickname": "테스트닉네임",
        "profileUrl": null,
        "clubId": 6,
        "joinStateCode": 3
    }
]
```

- 실패(403)

```json
{
   "message": "권한이 없습니다."
}
```

---

## 3-8. 동아리 가입 신청자 목록 조회

- 클럽에 가입신청을 한 사용자 목록을 반환한다.
- `페이징 옵션 O`

#### 제약사항

- 동아리 운영진/마스터 권한인 사용자만 사용가능

### URL

- `GET /api/clubs/{clubId}/non-member`

### Request

- None 

### Response

- 성공(200)

```json
[
    {
        "userId": 4,
        "email": "test4@gmail.com",
        "name": "test13",
        "nickname": "testNickname4",
        "profileUrl": null,
        "clubId": 1,
        "joinStateCode": 4
    },
    {
        "userId": 3,
        "email": "test3@gmail.com",
        "name": "test12",
        "nickname": "testNickname3",
        "profileUrl": null,
        "clubId": 1,
        "joinStateCode": 4
    },
    {
        "userId": 2,
        "email": "test2@gmail.com",
        "name": "test11",
        "nickname": "testNickname2",
        "profileUrl": null,
        "clubId": 1,
        "joinStateCode": 4
    }
]
```

- 실패(403)

```json
{
   "message": "권한이 없습니다."
}
```

---

## 3-9. 동아리 가입 신청

- 동아리 가입신청을 할 수 있다.

#### 제약사항

- 동아리 가입신청자/멤버/운영진/마스터 권한인 사용자는 사용불가능 
- 위 사용자들을 제외한 사용자만 사용가능

### URL

- `POST /api/clubs/{clubId}/member`

### Request

- None

### Response

- 성공(200)

```
```

- 실패(400)

```json
{
   "message": "존재하지 않는 클럽입니다."
}
```

- 실패(403), 이미 동아리 회원인 경우

```json
{
   "message": "이미 가입한 동아리입니다."
}
```

- 실패(403), 동아리 가입 신청을 했는데 또 신청하는 경우

```json
{
   "message": "이미 동아리 가입신청을 완료한 상태입니다."
}
```

---

## 3-10. 동아리 탈퇴

- 동아리를 탈퇴할 수 있다.

#### 제약사항

- 동아리 내 멤버/운영진/마스터 권한인 사용자만 사용가능

### URL

- `DELETE /api/clubs/{clubId}/member`

### Request

- None

### Response

- 성공(200)

```
```

- 실패(403), 가입한 동아리가 아닌 경우

```json
{
   "message": "가입한 동아리가 아니라서 탈퇴할 수 없습니다."
}
```

- 실패(403), 마스터는 동아리 탈퇴 불가능. 마스터 양도 후 탈퇴하거나, 동아리 삭제만 가능

```json
{
   "message": "마스터는 탈퇴할 수 없습니다. 동아리 마스터를 변경하거나 동아리를 삭제하세요."
}
```

---

## 3-11. 동아리 강퇴

- userId에 해당하는 사용자를 동아리에서 탈퇴시킬 수 있다.
- 운영진은 멤버만 탈퇴시킬 수 있다.
- 마스터는 운영진/멤버를 탈퇴시킬 수 있다.

#### 제약사항

- 동아리 운영진/마스터 권한인 사용자만 사용가능

### URL

- `DELETE /api/clubs/{clubId}/member/{userId}`

### Request

- None

### Response

- 성공(200)

```
```

- 실패(403)

```json
{
   "message": "권한이 없습니다."
}
```

- 실패(403), 자기 자신은 강퇴 불가능

```json
{
   "message": "자기 자신은 강퇴시킬 수 없습니다."
}
```

---

## 3-12. 가입신청 승인

- 동아리 가입 신청을 한 userId에 해당하는 사용자를 동아리 멤버로 변경한다. 

#### 제약사항

- 동아리 운영진/마스터 권한인 사용자만 사용가능

### URL

- `PUT /api/clubs/{clubId}/join-approval/{userId}`

### Request

- None

### Response

- 성공(200)

```
```

- 실패(400), 가입 신청을 하지 않은 사용자를 동아리 멤버로 변경하려는 경우

```json
{
   "message": "가입 신청 대기중인 회원만 가입신청 승인을 할 수 있습니다."
}
```

- 실패(403)

```json
{
   "message": "권한이 없습니다."
}
```

---

## 3-13. 동아리 멤버로 변경

- 동아리 회원인 userId에 해당하는 사용자를 동아리 멤버로 변경한다. (운영진 => 동아리 멤버, 동아리 멤버 => 동아리 멤버)

#### 제약사항

- 동아리 마스터 권한인 사용자만 사용가능

### URL

- `PUT /api/clubs/{clubId}/member/{userId}`

### Request

- None

### Response

- 성공(200)

```
```

- 실패(400), 마스터가 자기 자신을 동아리 멤버로 변경하려는 경우

```json
{
   "message": "마스터는 동아리 멤버로 변경할 수 없습니다."
}
```

- 실패(400), 동아리 멤버가 아닌 사용자를 동아리 멤버로 변경하려는 경우
  - 동아리 멤버가 아닌 사용자를 동아리 멤버로 변경하고 싶다면 `'가입신청 승인' API`를 사용할 것

```json
{
   "message": "동아리 회원이 아닌 사용자는 동아리 멤버로 변경할 수 없습니다."
}
```

- 실패(403)

```json
{
   "message": "권한이 없습니다."
}
```

---

## 3-14. 동아리 운영진으로 변경

- userId에 해당하는 사용자를 동아리 운영진으로 변경한다. 

#### 제약사항

- 동아리 마스터 권한인 사용자만 사용가능

### URL

- `PUT /api/clubs/{clubId}/manager/{userId}`

### Request

- None

### Response

- 성공(200)

```
```

- 실패(400), 마스터가 자기 자신을 운영진으로 변경하려는 경우

```json
{
   "message": "마스터는 운영진으로 변경할 수 없습니다."
}
```

- 실패(400), 동아리 멤버가 아닌 사용자를 운영진으로 변경하려는 경우

```json
{
   "message": "동아리 회원이 아닌 사용자는 운영진으로 변경할 수 없습니다."
}
```

- 실패(403)

```json
{
   "message": "권한이 없습니다."
}
```

---

## 3-15. 동아리 마스터 변경

- 동아리 마스터(관리자)를 userId에 해당하는 사용자로 변경한다 

#### 제약사항

- 동아리 마스터 권한인 사용자만 사용가능
- 권한을 넘겨준 이전 마스터는 운영진 권한으로 변경된다.

### URL

- `PUT /api/clubs/{clubId}/master/{userId}`

### Request

- None

### Response

- 성공(200)

```
```

- 실패(400), 마스터가 자기 자신을 마스터로 변경하려는 경우

```json
{
   "message": "자기 자신을 마스터로 변경할 수 없습니다."
}
```

- 실패(403)

```json
{
   "message": "권한이 없습니다."
}
```

---

## 3-16. 동아리 마스터인지 확인

- 현재 로그인한 사용자의 동아리 마스터 여부를 판단한다.

### URL

- `GET /api/clubs/{clubId}/is-master`
- `GET /api/clubs/1/is-master`

### Response

- 성공(200)
  - 사용자가 마스터 권한인 경우: true
  - 사용자가 운영진 권한인 경우: false
  - 사용자가 회원 권한인 경우: false

```json
{
    "result": false
}

{
    "result": true
}
```

---

## 3-17. 동아리 운영진인지 확인

- 현재 로그인한 사용자의 동아리 운영진 여부를 판단한다.

### URL

- `GET /api/clubs/{clubId}/is-manager`
- `GET /api/clubs/1/is-manager`

### Response

- 성공(200)
  - 사용자가 마스터 권한인 경우: true
  - 사용자가 운영진 권한인 경우: true
  - 사용자가 회원 권한인 경우: false

```json
{
    "result": false
}

{
    "result": true
}
```

---

## 3-18. 동아리 회원인지 확인

- 현재 로그인한 사용자의 동아리 회원 여부를 판단한다.

### URL

- `GET /api/clubs/{clubId}/is-member`
- `GET /api/clubs/1/is-member`

### Response

- 성공(200)
  - 사용자가 마스터 권한인 경우: true
  - 사용자가 운영진 권한인 경우: true
  - 사용자가 회원 권한인 경우: true

```json
{
    "result": false
}

{
    "result": true
}
```

---

# 4. Post 

## 4-1. 동아리 게시판 글 작성

- 사용자가 본인이 가입한 동아리라면 글을 작성할 수 있다.

### URL

- `POST api/post?clubId={clubId}`

### Request

| param    | type         | required | description                                         |
|----------|--------------|----------|------------------------------------|
| title    | string       | true     | 제목                |
| content  | string       | true     | 내용                            |


```json    
{
    "title": "포스트수정제목",
    "content": "포스트수정내용"
}    
```
- 실패(403)
```json
{
    "message": "not a member of the club"
}
```
### Response

- 성공(200)

---

## 4-2. 동아리 글 조회

- 사용자가 본인이 가입한 동아리라면 글 목록을 보여준다.

### URL

- `GET api/post?clubId={clubId}`

### Request

- None

### Response

- 성공(200)

```json
[
    {
        "postId" : 40
        "profileUrl": null,
        "nickname": "updatedNickname",
        "title": "포스트제목",
        "content": "포스트내용",
        "createdAt": "2022-03-29T18:32:59.439924",
        "commentCnt": 0
    },
    {
        "postId" : 39
        "profileUrl": null,
        "nickname": "updatedNickname",
        "title": "제목2",
        "content": "내용2",
        "createdAt": "2022-03-29T18:18:55.394366",
        "commentCnt": 0
    },
    {
        "postId" : 38
        "profileUrl": null,
        "nickname": "updatedNickname",
        "title": "제목2",
        "content": "내용2",
        "createdAt": "2022-03-29T18:18:54.838808",
        "commentCnt": 0
    }
]
```

- 실패(403)
```json
{
   "message": "not a member of the club"
}
```
---

## 4-3. 동아리 글 수정

- 작성자만 수정이 가능하다.

### URL

- `PUT api/post/{postId}?clubId={clubId}`

### Request

| param    | type         | required | description                          |
|----------|--------------|----------|------------------------------------|
| title  | string       | true     | 수정할 제목                            |
| content  | string       | true     | 수정할 내용                        |

```json    
{
    "title": "수정제목",
    "content": "수정내용"
}    
```

### Response

- 성공(200)

- 글 작성자가 아닐 경우(403)
```json
{
   "message": "No authority to update"
}
```
- 동아리 회원이 아닐 경우(403)
```json
{
   "message": "not a member of the club"
}
```
---

## 4-4. 동아리 글 삭제

- 작성자뿐만 아니라 운영자도 글 삭제가 가능하다.

### URL

- `DELETE api/post/{postId}?clubId={clubId}`

### Request

- None
    
### Response

- 성공(200)

- 실패(403)
```json
{
    "message": "No authority to delete"
}
```
---

# 5. Comment

## 5-1. 댓글 가져오기

- 글을 누르면 누른 글과 글에 딸린 댓글들을 가져옵니다.

### URL

- `Get api/comment?postId={postId}`

### Request
   
- None

### Response

- 성공(200)

```json
{
    "postDto": {
        "postId": 44,
        "profileUrl": null,
        "nickname": "updatedNickname",
        "title": "제목4",
        "content": "내용4",
        "createdAt": "2022-03-29T18:21:04.579879",
        "commentCnt": 2
    },
    "commentData": [
        {
            "commentId": 9,
            "profileUrl": null,
            "nickname": "테스트닉네임",
            "content": "댓글",
            "createdAt": "2022-03-29T18:26:45.015545"
        },
        {
            "commentId": 10,
            "profileUrl": null,
            "nickname": "테스트닉네임",
            "content": "댓글",
            "createdAt": "2022-03-29T18:26:56.183985"
        }
    ]
}
```
- 글을 찾을 수 없는 경우(400)
```json
{
   "message" : "Can not find post by postId: {}"
}
```
---

## 5-2. 댓글 수정

- 작성자만 수정이 가능하다.

### URL

- `PUT api/comment/{commentId}`

### Request

| param    | type         | required | description                          |
|----------|--------------|----------|------------------------------------|
| content  | string       | true     | 내용                            |

```json    
{
    "content": "수정수정수정"
}    
```

### Response

- 성공(200)

- 실패(403)
```json
{ 
   "message" : "No Authority to update"
}
```
---

## 5-3. 댓글 작성

- 글에 댓글을 작성한다.

### URL

- `POST api/comment`

### Request

| param    | type         | required | description                                         |
|----------|--------------|----------|------------------------------------|
| postId   | Long         | true     | 글Id                |
| content  | string       | true     | 내용                            |


```json    
{
    "postId": 46,
    "content": "댓글내용"
}    
```

### Response

- 성공(200)

---

## 5-4. 댓글 삭제

- 작성자뿐만 아니라 운영진도 삭제 가능하다.

### URL

- `DELETE api/comment/{commentId}?clubId={clubId}`

### Request

- None

### Response

- 성공(200)

- 실패(403)
```json
{ 
   "message" : "No Authority to delete"
}
```



---
