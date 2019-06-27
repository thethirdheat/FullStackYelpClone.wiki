
User

| column name     | data type | details                    |
|-----------------|-----------|----------------------------|
| id              | integer   | not null, primary key      |
| first_name      | string    | not null                   |
| last_name       | string    | not null                   |
| username        | string    | not null ,indexed , unique |
| email           | string    | not null, indexed, unique  |
| zip_code        | integer   | not null                   |
| birth_date      | integer   | not null                   |
| password_digest | string    | not null                   |
| session_token   | string    | not null, indexed, unique  |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |




Buisness

| column name     | data type | details                    |
|-----------------|-----------|----------------------------|
| id              | integer   | not null, primary key      |
| first_name      | string    | not null                   |
| last_name       | string    | not null                   |
| username        | string    | not null ,indexed , unique |
| email           | string    | not null, indexed, unique  |
| zip_code        | integer   | not null                   |
| birth_date      | integer   | not null                   |
| password_digest | string    | not null                   |
| session_token   | string    | not null, indexed, unique  |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |



Reviews
| column name | data type | details               |
|-------------|-----------|-----------------------|
| userid      | integer   | not null, primary key |
| buisness id | integer   | not null, primary key |
| rating      | string    | not null              |
| comment     | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |