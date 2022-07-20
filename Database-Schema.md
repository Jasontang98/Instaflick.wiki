![drawSQL-export-2022-07-20_09_22](https://user-images.githubusercontent.com/96891670/180033547-9a1caf6d-a006-4893-9fd4-39872cec6d04.png)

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
| created_at   | timestamp | not null              |
* `userId` references `User` table

## Comment
| column name | data type | detail                |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id      | integer   | not null, foreign key |
| image_id     | integer   | not null, foreign key |
| comment     | text      | not null              |
| created_at   | timestamp | not null              |
* `userId` references `User` table
* `imageId` references `Image` table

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
