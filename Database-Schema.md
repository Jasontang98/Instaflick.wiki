![drawSQL-export-2022-07-20_09_23](https://user-images.githubusercontent.com/96891670/180033687-32d7a4e4-f8b9-40fd-b2cd-62c20f786c7e.png)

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
| id | integer | not null, primary key |
| user_id      | integer   | not null, foreign key |
| image_id     | integer   | not null, foreign key |
* `user_id` references `User` table
* `image_id` references `Image` table

## CommentLike
| column name | data type | detail                |
|-------------|-----------|-----------------------|
| id | integer | not null, primary key |
| user_id      | integer   | not null, foreign key |
| comment_id   | integer   | not null, foreign key |
* `user_id` references `User` table
* `comment_id` references `Comment` table
