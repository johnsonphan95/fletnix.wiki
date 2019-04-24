## `users`

| column name     | data type | details               |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* 

## `profiles`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| username    | string    | not null, unique      |
| user_id     | integer   | not null, foreign key |

* `user_id` references to `users`
## `movies`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| user_id     | integer   | not null, foreign key |

* `user_id` references to `users`

## `list`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |

* `user_id` references to `users`

## `list-item`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| movie_id    | integer   | not null, foreign key |
| list_id     | integer   | not null, foreign key |

* `movie_id` refereneces to `movies`
* `list_id` references to `list`