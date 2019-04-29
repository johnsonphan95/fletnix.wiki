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
| title       | string    | not null, indexed     |
| year        | integer   | not null              |
| description | text      | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `list`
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

## `profiles` (Bonus - implement later)
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, indexed, primary key |
| username    | string    | not null, unique      |
| user_id     | integer   | not null, unique, indexed, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references to `users`
