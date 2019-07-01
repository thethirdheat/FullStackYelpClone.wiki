
## `User`

| column name     | data type | details                    |
|-----------------|-----------|----------------------------|
| `id`              | integer   | not null, primary key      |
| `username`        | string    | not null ,indexed , unique |
| `email`           | string    | not null, indexed, unique  |
| `password_digest` | string    | not null                   |
| `session_token`   | string    | not null, indexed, unique  |
| `created_at`      | datetime  | not null                   |
| `updated_at`      | datetime  | not null                   |

Index at `id`, `username`, and `session_token`



## Business

| column name   | data type | details                    |
|---------------|-----------|----------------------------|
| `id`            | integer   | not null, primary key      |
| `user_id`       | integer   | not null, indexed          |
| `business_name` | string    | not null                   |
| `address`       | string    | not null, indexed, unique  |
| `phone_number`  | string    | not null ,indexed , unique |
| `website`       | string    |                            |
| `business_type` | string    | not_null                   |
| `created_at`    | datetime  | not null                   |
| `updated_at`    | datetime  | not null                   |



## Reviews

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `user_id`      | integer   | not null, primary key |
| `business_id` | integer   | not null, primary key |
| `rating`      | string    | not null              |
| `comment`     | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |