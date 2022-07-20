![drawSQL-export-2022-07-19_15_37](https://user-images.githubusercontent.com/96891670/179860039-a709f9f6-6c2f-46ac-9c46-bcaab4acebd6.png)

## User
| column name    | data type | detail                |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| username       | string    | not null, unique      |
| email          | string    | not null, unique      |
| hashed_password| binary    | not null              |
| prof_pic_url     | string    |                       |
| description    | text      |                       |

## Image
| column name | data type | detail                |
|-------------|-----------|-----------------------|
| id          | string    | not null, primary key |
| user_id     | integer   | not null, foreign key |
| image_url    | string    | not null              |
| description | text      |               |
| likes       | integer   | foreign key           |
| created_at   | timestamp | not null              |
* `userId` references `User` table
* `likes` references `Image_Like` table

## Comment
| column name | data type | detail                |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id      | integer   | not null, foreign key |
| image_id     | integer   | not null, foreign key |
| comment     | text      | not null              |
| likes       | integer   | foreign key           |
| created_at   | timestamp | not null              |
* `userId` references `User` table
* `imageId` references `Image` table
* `likes` references `Comment_Like` table

## ImageLike
| column name | data type | detail                |
|-------------|-----------|-----------------------|
| user_id      | integer   | not null, foreign key |
| image_id     | integer   | not null, foreign key |
* `user_id` references `User` table
* `image_id` references `Image` table

## CommentLike
| column name | data type | detail                |
|-------------|-----------|-----------------------|
| user_id      | integer   | not null, foreign key |
| comment_id   | integer   | not null, foreign key |
* `user_id` references `User` table
* `comment_id` references `Comment` table
