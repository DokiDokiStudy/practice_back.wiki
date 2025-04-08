## 유저 CRUD 기능 명세

## User Table

```
Table users {

id char(36) [pk,  note:  'UUID']

email varchar(255) [not  null,  unique]

password varchar(255) [not  null]

nick_name varchar(30) [not  null,  note:  '닉네임 또는 사용자 이름']

is_active boolean [not  null,  default: true,  note:  '활성 상태 여부']

role enum('user',  'admin') [not  null,  default:  'user',  note:  '유저 권한']

created_at datetime [default:  `CURRENT_TIMESTAMP`,  note:  '생성일']

updated_at datetime [default:  `CURRENT_TIMESTAMP`,  note:  '수정일']

deleted_at datetime [note:  '삭제일시']

}
```

![스크린샷 2025-04-08 오후 9 29 03](https://github.com/user-attachments/assets/4b54313e-25eb-46a0-aad4-72c307fe3148)


**1. 회원가입 (Signup)**

• **Endpoint**: POST /api/users

•  **설명**: 사용자가 이메일, 비밀번호, 닉네임을 입력하여 계정을 생성


**요청 (Request Body)**

```json
{
  "email": "user@example.com",
  "password": "securePassword123!",
  "name": "홍길동"
}
```

**응답 (성공)**

```
{
  "id": "user-uuid",
  "email": "user@example.com",
  "name": "홍길동",
  "createdAt": "2025-04-08T10:20:30Z"
}
```

**유효성 검증**

- 이메일 형식이 아닌 경우  (Invalid email format)
- 이메일 길이가 255자 이상인 경우 (Invalid email format)
- 이메일 중복, 닉네임 중복 (Email already exists)
- 비밀번호 8자 미만인 경우 (Password too short) 
- 비밀번호 형식이 올바르지 않을 경우  (8~100자, 영문/숫자/특수문자 조합) 
   (Password must include letters, numbers, and special characters)
- 닉네임이 2자 미만인 경우 (Name must be at least 2 characters)


  

----------

**2. 로그인 (Login)**

• **Endpoint**: POST /api/auth/login

•  **설명**: 이메일/비밀번호로 로그인 시도
  

**요청 (Request Body)****

```
{
  "email": "user@example.com",
  "password": "securePassword123!"
}
```

**응답 (성공)**

```
{
  "nickName": "도키도키"
}
```

**유효성 검증**

- 이메일 존재 하지 않을 경우 (Unauthorized)
- 입력한 평문 비밀번호와 DB 저장 값 비교
- 필드 누락 (Email and password are required)

----------

**3. 이메일 중복 확인**

• **Endpoint**: GET /api/users/check-email?email=user@example.com

•  **설명**: 이메일 사용 가능 여부를 확인합니다.


**응답 (성공)**

```
{
  "available": true
}
```

----------

**4. 회원 정보 수정 (Update)**

• **Endpoint**: PATCH /api/users/:id

•  **설명**: 사용자가 자신의 이메일, 비밀번호, 닉네임 중 일부를 변경

  

**요청 (Request Body)**

```
{
  "email": "new_email@example.com",
  "password": "NewSecurePassword123!",
  "nickName": "새로운닉네임"
}
```

모든 필드는 선택(optional)이며, 최소 1개 이상 변경 필드를 포함해야 합니다.

**응답 (성공)**

```
{
  "id": "user-uuid",
  "email": "new_email@example.com",
  "name": "새로운닉네임",
  "updatedAt": "2025-04-08T13:12:00Z"
}
```

----------

**유효성 검증**

- 이메일 형식 위반 시
- 이메일 255자 초과시 
- 이메일 중복 
- 비밀번호 유효성 
- 닉네임 중복 
- 닉네임 길이 2자 미만 255자 초과시
- 변경 필드가 하나 없을 경우 

 
----------

**5. 회원 탈퇴 (Delete)**

• **Endpoint**: DELETE /api/users/:id

•  **설명**: 사용자가 자신의 계정을 삭제 (Soft Delete 방식 사용)

----------

**응답 (성공)**

```
{
  "message": "User has been deactivated successfully."
}
```

----------

**유효성 검증**

- 존재 하지 않은 유저일 경우 
- 이미 삭제된 계정일 경우 
  