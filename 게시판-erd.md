https://dbdiagram.io/d/680906a81ca52373f5117224
<img width="849" alt="스크린샷 2025-04-24 오전 12 29 21" src="https://github.com/user-attachments/assets/c59b42b5-baa2-452f-9ec7-8fcf377826db" />


```
Table users {
  id char(36) [pk, note: 'UUID']
  email varchar(255) [not null, unique]
  password varchar(255) [not null]
  nick_name varchar(30) [not null, note: '닉네임']
  is_active boolean [not null, default: true]
  role enum('user', 'admin') [not null, default: 'user']
  created_at datetime [default: `CURRENT_TIMESTAMP`]
  updated_at datetime [default: `CURRENT_TIMESTAMP`]
  deleted_at datetime
}

Table categories {
  id int [pk, increment]
  name varchar(30) [not null, unique]
  created_at datetime [default: `CURRENT_TIMESTAMP`]
}

Table boards {
  id int [pk, increment]
  title varchar(100) [not null]
  content text [not null]
  author_id char(36) [not null, ref: > users.id]
  category_id int [not null, ref: > categories.id]
  is_active boolean [not null, default: true]
  view_count int [not null, default: 0]
  created_at datetime [default: `CURRENT_TIMESTAMP`]
  updated_at datetime [default: `CURRENT_TIMESTAMP`]
  deleted_at datetime
}

Table comments {
  id int [pk, increment]
  content text [not null]
  author_id char(36) [not null, ref: > users.id]
  board_id int [not null, ref: > boards.id]
  created_at datetime [default: `CURRENT_TIMESTAMP`]
  updated_at datetime [default: `CURRENT_TIMESTAMP`]
  deleted_at datetime
}
```

관계 | 설명
-- | --
users – boards | 1:N → 사용자는 여러 게시글 작성 가능
users – comments | 1:N → 사용자는 여러 댓글 작성 가능
boards – comments | 1:N → 하나의 게시글에 여러 댓글 가능
boards – categories | N:1 → 각 게시글은 하나의 카테고리에 소속됨, 하나의 카테고리는 여러 게시글을 가짐