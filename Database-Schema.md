![dbSchema](https://user-images.githubusercontent.com/76452664/113361788-92148200-9301-11eb-8240-3b254f2d25e7.PNG)

## users

| column name | data type |        details       |
| ----------- | --------- | -------------------- |
| id          | integer   | not null, serial, pk |
| username    | string    | not null, unique     |
| email       | string    | not null, unique     |
| hPassword   | string    | not null, unique     |
| created_at  | datetime  | not null             |
| updated_at  | datetime  | not null             |

## cities

| column name | data type |        details       |
| ----------- | --------- | -------------------- |
| id          | integer   | not null, serial, pk |
| name        | string    | not null, unique     |
| created_at  | datetime  | not null             |
| updated_at  | datetime  | not null             |

## questions

| column name | data type |        details       |
| ----------- | --------- | -------------------- |
| id          | integer   | not null, serial, pk |
| content     | string    | not null             |
| userId      | integer   | not null, fk         |
| cityId      | integer   | not null, fk         |
| created_at  | datetime  | not null             |
| updated_at  | datetime  | not null             |
*  userId references users table
*  cityId references users table

## comments

| column name | data type |        details       |
| ----------- | --------- | -------------------- |
| id          | integer   | not null, serial, pk |
| content     | string    | not null             |
| userId      | integer   | not null, fk         |
| questionsId | integer   | not null, fk         |
| created_at  | datetime  | not null             |
| updated_at  | datetime  | not null             |
* userId references users table
* questionId references questions table

## votes

| column name | data type |        details       |
| ----------- | --------- | -------------------- |
| id          | integer   | not null, serial, pk |
| vote        | integer   | not null             |
| userId      | integer   | not null, fk         |
| commentId   | integer   | not null, fk         |
| created_at  | datetime  | not null             |
| updated_at  | datetime  | not null             |
* userId references users table
* commentId references comments table
