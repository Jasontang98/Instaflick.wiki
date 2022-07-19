![drawSQL-export-2022-07-18_22_12](https://user-images.githubusercontent.com/96891670/179670073-a2060a39-6cf4-4374-a514-283bcb0e2ef9.png)

## User
| column name    | data type | detail                |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| username       | string    | not null, unique      |
| email          | string    | not null, unique      |
| hashedPassword | binary    | not null              |
| profPicUrl     | string    | not null              |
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

## Like
| column name | data type | detail                |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| imageId     | integer   | not null, foreign key |
| commentId   | integer   | not null, foreign key |
* `userId` references `User` table
* `imageId` references `Image` table
* `commentId` references `Comment` table