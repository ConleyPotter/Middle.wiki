# Database Schema

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on session_token, unique: true
* index on email, unique: true

## `articles`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| body        | string    | not null                       |
| author_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null`                      |
| updated_at  | datetime  | not null                       |
`
* `user_id` references `users`
* `article_id` references `articles`
* index on `[:article_id, :user_id]`
* index on `:user_id`

## `claps`
| column name | data type | details                                                   |
|-------------|-----------|-----------------------------------------------------------|
| id          | integer   | not null, primary key                                     |
| user_id     | integer   | not null, indexed, foreign key                            |
| likable     | integer   | polymorphic, foreign key (either an article or a comment) |
| created_at  | datetime  | not null                                                  |
| updated_at  | datetime  | not null                                                  |

* `user_id` references `users`
* `likable` references either `articles` or `comments`
* index on `[:likable, :user_id], unique: true`
* index on `:user_id`

## `comments`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| body        | string    | not null                       |
| article_id  | string    | not null, indexed, foreign key |
| author_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `author_id` references `users`
* `article_id` references `articles`
* index on article_id
* index on `author_id`

## `follows`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, indexed, foreign key |
| author_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* user_id references users
* author_id references users
* index on [:author_id, :user_id], unique: true
* index on :user_id