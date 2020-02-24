# Database Schema

### `users`
| column name       | data type |          details          |
|-------------------|-----------|:-------------------------:|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `gender`          | string    |                           |
| `age`             | integer   |                           |
| `bio`             | text      |                           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created at`      | datetime  | not null                  |
| `updated at`      | datetime  | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### `tracks`
| column name   | data type |             details            |
|---------------|-----------|:------------------------------:|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `artist_name' | string    | not null                       |
| `artist_id`   | integer   | not null, indexed              |
| `description` | text      |                                |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created at`  | integer   | not null                       |
| `updated at`  | integer   | not null                       |
* index on `artist_id`
* index on `user_id`
* `user_id` references `users`

### `comments`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `body`       | text      | not null                       |
| `track_id`   | integer   | not null, indexed, foreign key |
| `user_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* index at `track_id`
* index at `user_id`
* `user_id` references `users`
* `track_id` references `tracks`