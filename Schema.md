# Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key, indexed |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## `movies`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, indexed, primary key |
| title       | string    | not null              |
| year        | integer   | not null              |
| description | text      | not null              |
| rating      | string    | not null              |
| run_time    | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `my_lists`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, indexed, primary key |
| user_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references to `users`

## `list_movies`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, indexed, primary key |
| list_id     | integer   | not null, indexed, foreign key |
| movie_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `genres`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, indexed, primary key |
| type        | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `movies_by_genre`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, indexed, primary key |
| genre_id    | integer   | not null, indexed, foreign key |
| movie_id    | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


