
## `User`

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




## Business

| column name   | data type | details                    |
|---------------|-----------|----------------------------|
| id            | integer   | not null, primary key      |
| user_id       | integer   | not null, indexed          |
| buisness_name | string    | not null                   |
| address       | string    | not null, indexed, unique  |
| phone_number  | string    | not null ,indexed , unique |
| website       | string    |                            |
| buisness_type | string    | not_null                   |
| created_at    | datetime  | not null                   |
| updated_at    | datetime  | not null                   |



## Reviews

| column name | data type | details               |
|-------------|-----------|-----------------------|
| user_id      | integer   | not null, primary key |
| buisness_id | integer   | not null, primary key |
| rating      | string    | not null              |
| comment     | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |