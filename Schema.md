# Database Schema

## `users`

| column name       | data type | details                   |
|:------------------|:----------|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `drinks`

| column name | data type | details               |
|:------------|:----------|:----------------------|
| `id`        | integer   | not null, primary key |
| `brand`     | string    | not null              |
| `name`      | string    | not null              |

* index on `[brand, name], unique: true`

## `checkins`

| column name | data type | details               |
|:------------|:----------|:----------------------|
| `id`        | integer   | not null, primary key |
| `user_id`   | integer   | not null, indexed     |
| `drink_id`  | integer   | not null, indexed     |
| `rating`    | integer   | not null              |
| `comments`  | string    |                       |

* `user_id` references `users`
* `drink_id` references `drinks`
* index on `user_id`
* index on `drink_id`