https://dbdiagram.io/d/Copy-of-Untitled-Diagram-6819dfdf5b2fc4582f67efe5

<img width="698" alt="스크린샷 2025-05-06 오후 7 04 42" src="https://github.com/user-attachments/assets/989b9130-d82f-48ab-b298-3ee830c6a80d" />


```
Table users {
  id char(36) [pk, note: 'UUID']
  email varchar(255) [not null, unique]
  password varchar(255) [not null]
  nickName varchar(30) [not null, note: '닉네임']
  isActive boolean [not null, default: true]
  role enum('user', 'admin') [not null, default: 'user']
  securityQuestion varchar(255) [not null, note: '비밀번호 찾기용 질문']
  securityAnswer varchar(255) [not null, note: '질문에 대한 답']
  createdAt datetime [default: `CURRENT_TIMESTAMP`]
  updatedAt datetime [default: `CURRENT_TIMESTAMP`]
  deletedAt datetime
}

Table categories {
  id int [pk, increment]
  name varchar(30) [not null, unique]
  createdAt datetime [default: `CURRENT_TIMESTAMP`]
}

Table subcategories {
  id int [pk, increment]
  categoryId int [not null, ref: > categories.id]
  name varchar(30) [not null, unique]
  createdAt datetime [default: `CURRENT_TIMESTAMP`]
}

Table boards {
  id int [pk, increment]
  title varchar(100) [not null]
  content text [not null]
  authorId char(36) [not null, ref: > users.id]
  categoryId int [not null, ref: > categories.id]
  subcategoryId int [ref: > subcategories.id]
  isActive boolean [not null, default: true]
  viewCount int [not null, default: 0]
  createdAt datetime [default: `CURRENT_TIMESTAMP`]
  updatedAt datetime [default: `CURRENT_TIMESTAMP`]
  deletedAt datetime
}

Table comments {
  id int [pk, increment]
  content text [not null]
  authorId char(36) [not null, ref: > users.id]
  boardId int [not null, ref: > boards.id]
  parentId int [ref: > comments.id, note: 'NULL이면 일반 댓글, 있으면 대댓글']
  createdAt datetime [default: `CURRENT_TIMESTAMP`]
  updatedAt datetime [default: `CURRENT_TIMESTAMP`]
  deletedAt datetime
}

Table commentLikes {
  commentId int [ref: > comments.id]
  userId char(36) [ref: > users.id]
  primary key (commentId, userId)
  createdAt datetime [default: `CURRENT_TIMESTAMP`]
}
```

관계 | 설명
-- | --
users – boards | 1:N → 사용자는 여러 게시글 작성 가능
users – comments | 1:N → 사용자는 여러 댓글 작성 가능
users - commentLikes | 1:N -> 사용자는 여러 댓글에 좋아요를 누를 수 있음 
boards – comments | 1:N → 하나의 게시글에 여러 댓글 가능
boards – categories | N:1 → 각 게시글은 하나의 카테고리에 소속됨, 하나의 카테고리는 여러 게시글을 가짐
boards - subcategories | N:1 -> 하나의 게시글은 하나의 세부 카테고리에 소속될 수 있음, 하나의 세부 카테고리는 여러 게시글을 가질 수 있음 
categories - subcategories | 1:N -> 하나의 카테고리는 하나의 세부 카테고리를 가질 수 있음 
comments - comments | 1:N -> 하나의 댓글은 여러개의 대댓글을 가질 수 있음 
comments -> commentsLikes | -> 1:N 하나의 댓글은 여러 사용자에게 좋아요를 받을 수 있음 
users -> commentsLikes | -> 하나의 사용자가 여러 댓글을 좋아요 누를 수 있고, 하나의 댓도 여러 사용자로부터 좋아요를 받을 수 있음 (commentsLikes 테이블이 연결 역할)



