## Users 

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| name            | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


## Stories 

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, indexed, primary key |
| title       | string    | not null, unique               |
| body        | text      | not null                       |
| author_id   | integer   | foreign key                    |
| category_id | integer   | foreign key                    |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

author_id references users table
category_id references category table

## Responses

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, indexed, primary key |
| user_id     | integer   | not null, foreign_key          |
| story_id    | integer   | not null, foreign_key          |
| title       | string    | not null                       |
| body        | string    |                                |
| created_at  | datetime  | not null                       |
| updated at  | datetime  | not null                       |

user_id references users table 
story_id references stories table

## Faves

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| story_id    | integer   | not null, indexed, foreign key |
| user_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |


story_id references stories table 

## Categories

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, unique      |
| description | string    | not null              |
| created_at  | datetime  | not null              |
| updated at  | datetime  | not null              |