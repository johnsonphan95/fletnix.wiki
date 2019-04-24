## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* `email` indexed on 


## `profiles`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| username    | string    | not null, unique      |
| user_id     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references to `users`

## `movies`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null, indexed     |
| description | text      | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


* `user_id` references to `users`
* `title` index on 

## `list`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| list_id     | integer   | not null, foreign key |
| movie_id    | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references to `users`
* `profile_id` references to `profiles`
* `movie_id` references to `movies`
