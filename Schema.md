# Database Schema
## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`        | string    | not null |
| `last_name`        | string    | not null|
| `email`           | string    | not null, indexed, unique |
| `bio`           | string    || 
| `birthday`           | date    || 
| `location`           | string    | | 
| `work`           | string    |  | 
| `school`           | string    | |  
| `gender`           | string    | |  
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  | 

* index on `email, unique: true`
* index on `session_token, unique: true`

## `friend_requests`
| column name  | data type | details                                       |
|--------------|-----------|-----------------------------------------------|
| `id`           | integer   | not null, primary key                         |
| `requester_id` | integer   | not null, indexed, foreign_key                         |
| `requested_id` | integer   | not null, indexed, foreign_key, unique to requester_id |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  | 

* `requester_id` and `requested_id` reference the `users` table
* index on `requester_id`
* index on `requested_id, unique: true (scope: requester_id)`

## `friendships`
| column name  | data type | details                                       |
|--------------|-----------|-----------------------------------------------|
| `id`           | integer   | not null, primary key                         |
| `friend_a` | integer   | not null, indexed, foreign_key                         |
| `friend_b` | integer   | not null, indexed, foreign_key|
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  | 

* `friend_a` and `friend_b` reference the `users` table
* index on `friend_a`
* index on `friend_b`

## `posts`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `author_id`   | integer   | not null, indexed, foreign_key |
| `body`        | string    | not null              |      |
| `wall_id`     | integer   | not null, indexed, foreign_key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  | 

* `author_id` and `wall_id` reference the `users` table
* index on `author_id` 
* index on `wall_id`

## `comments`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `author_id`   | integer   | not null, indexed, foreign_key |
| `body`        | string    | not null              |
| `post_id`     | integer   | not null, indexed, foreign_key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  | 

* `author_id` references the `users` table
* `post_id` references the `posts` table
* index on `author_id`
* index on `post_id`

## `likes`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `likeable_id` | integer   | not null, indexed, foreign_key |
| `likeable_type` | string| not null|
| `user_id`     | integer   | not null, indexed, foreign_key |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  | 

* `likeable_id` will be used for a polymorphic association, and references either the `posts` or `comments` table
* `likeable_type` will be used to determine which table `likeable_id` references
* `user_id` references the `users` table
* index on `likeable_id`
* index on `likeable_type`
