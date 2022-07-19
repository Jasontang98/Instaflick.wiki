![drawSQL-export-2022-07-19_15_37](https://user-images.githubusercontent.com/96891670/179860039-a709f9f6-6c2f-46ac-9c46-bcaab4acebd6.png)

## User
| column name    | data type | detail                |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| username       | string    | not null, unique      |
| email          | string    | not null, unique      |
| hashedPassword | binary    | not null              |
| profPicUrl     | string    |                       |
| description    | text      |                       |

## Image
| column name | data type | detail                |
|-------------|-----------|-----------------------|
| id          | string    | not null, primary key |
| userId      | integer   | not null              |
| imageUrl    | string    | not null              |
| description | text      | not null              |
| createdAt   | timestamp | not null              |
* `userId` references `User` table

## Comment
| column name | data type | detail                |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| imageId     | integer   | not null, foreign key |
| comment     | text      | not null              |
| createdAt   | timestamp | not null              |
* `userId` references `User` table
* `imageId` references `Image` table

## ImageLike
| column name | data type | detail                |
|-------------|-----------|-----------------------|
| userId      | integer   | not null, foreign key |
| imageId     | integer   | not null, foreign key |
* `userId` references `User` table
* `imageId` references `Comment` table

## CommentLike
| column name | data type | detail                |
|-------------|-----------|-----------------------|
| userId      | integer   | not null, foreign key |
| commentId   | integer   | not null, foreign key |
* `userId` references `User` table
* `commentId` references `Comment` table
