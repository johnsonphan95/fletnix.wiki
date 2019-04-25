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
| user_id     | integer   | not null, unique, indexed, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references to `users`

## `content`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| tv_show_id  | integer   | indexed, foreign key  |
| title       | string    | not null, indexed     |
| genre       | string    | not null, indexed     |
| description | text      | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `tv_show_id` references to `tv_shows`
* `title` index on 

## `tv_shows`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null, indexed     |
| content_id  | integer   | not null, foreign key |
| description | text      | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `title` index on 
* `content_id` references to `content`

## `list`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| profile_id  | integer   | not null, foreign key |
| content_id  | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references to `users`
* `profile_id` references to `profiles`
* `content_id` references to `content`
