# Database Schema
## users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed         |
| first_name      | string    |                           |
| last_name       | string    |                           |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updates_at      | datetime  | not null                  |
# shoes
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| style       | string    | not null              |
| material    | string    | not null              |
| gender      | string    | not null              |
| price       | integer   | not null              |