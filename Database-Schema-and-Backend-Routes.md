![](https://ibb.co/MGBb2rs)

## User
| Column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | integer   | not null, primary key   |
| username    | string    | not null                |
| password    | string    | not null                |
| email       | string    | not null, index, unique |
| created_at  | datetime  | not null                |
| updated_at  | datetime  | not null                |
* index on email, unique: true

