# Postgres Database Schema

## `users`
| column name  | data type  | details  |
|---|---|---|
| id  | bigint  | not_null, primary key  | 
| name  | string  | not_null, indexed, unique  |
| email  | string  | not_null, indexed, unique  |
| password_digest  | string  | not_null   |
| session_token  | string  | not_null, indexed, unique  |
| created_at  | datetime  |  not_null |
| updated_at  | datetime  | not_null  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many chirps
* has_many likes