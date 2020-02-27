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

## `breweries`

| column name  | data type | details                   |
|:-------------|:----------|:--------------------------|
| `id`         | integer   | not null, primary key     |
| `name`       | string    | not null, indexed, unique |
| `city`       | string    | not null                  |
| `state`      | string    |                           |
| `country`    | string    | not null                  |
| `description`| string    | not null                  |
| `created at` | datetime  | not null                  |
| `updated at` | datetime  | not null                  |

* index on `name, unique: true`

## `beers`

| column name  | data type | details               |
|:------------ |:----------|:----------------------|
| `id`         | integer   | not null, primary key |
| `brewery_id` | integer   | not null              |
| `name`       | string    | not null              |
| `type`       | string    | not null              |
| `subtype`    | string    | not null              |
| `abv`        | integer   | not null              |
| `ibu`        | integer   | not null              |
| `description`| string    | not null              |
| `created at` | datetime  | not null              |
| `updated at` | datetime  | not null              |

* `brewery_id` references `breweries`
* index on `name`
* index on `[brewery_id, name], unique: true`

## `checkins`

| column name  | data type | details               |
|:------------ |:----------|:----------------------|
| `id`         | integer   | not null, primary key |
| `user_id`    | integer   | not null, indexed     |
| `beer_id`    | integer   | not null, indexed     |
| `rating`     | integer   |                       |
| `body`       | string    |                       |
| `created at` | datetime  | not null              |
| `updated at` | datetime  | not null              |

* `user_id` references `users`
* `beer_id` references `beers`
* index on `user_id`
* index on `beer_id`