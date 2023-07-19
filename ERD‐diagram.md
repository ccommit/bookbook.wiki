```mermaid
classDiagram
direction BT
class book {
   varchar(50) title
   varchar(50) writer
   varchar(50) publisher
   varchar(50) cover_url
   bigint book_id
}
class category {
   varchar(50) category_name
   bigint category_id
}
class comment {
   bigint post_id
   bigint user_id
   bigint parent_id
   text content
   datetime created_at
   datetime updated_at
   tinyint(1) is_deleted
   bigint comment_id
}
class favorite_for_comment {
   bigint comment_id
   bigint user_id
   datetime created_at
   bigint favorite_id
}
class favorite_for_post {
   bigint post_id
   bigint user_id
   datetime created_at
   bigint favorite_id
}
class follow {
   bigint following_id
   bigint follower_id
   datetime created_at
   bigint follow_id
}
class notification {
   bigint user_id
   varchar(255) content
   datetime created_at
   bigint notification_id
}
class post {
   varchar(255) title
   text content
   int visibility
   int favorite_count
   datetime created_at
   datetime updated_at
   tinyint(1) is_deleted
   bigint post_id
}
class user {
   varchar(50) nickname
   varchar(255) email
   varchar(255) passwrod
   varchar(255) introduce
   datetime created_at
   datetime updated_at
   tinyint(1) is_deleted
   bigint user_id
}

comment  -->  comment : parent_id:comment_id
comment  -->  post : post_id
comment  -->  user : user_id
favorite_for_comment  -->  comment : comment_id
favorite_for_comment  -->  user : user_id
favorite_for_post  -->  post : post_id
favorite_for_post  -->  user : user_id
follow  -->  user : follower_id:user_id
follow  -->  user : following_id:user_id
notification  -->  user : user_id



```