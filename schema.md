# Database Schema
## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `email`         | string    | not null, indexed, unique |
| `first_name`    | string    |                           |
| `last_name`     | string    |                           |
|`password_digest`| string    | not null                  |
| `session_token` | string    | not null, indexed, unique |
| `created_at`    | datetime  | not null                  |
| `updates_at`    | datetime  | not null                  |
* index on `email`, unique: true
* index on `session_token`, unique: true
## `shoes`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `name`      | string    | not null              |
| `style`     | string    | not null              |
| `material`  | string    | not null              |
| `gender`    | string    | not null              |
| `price`     | integer   | not null              |
| `created_at`| datetime  | not null              |
| `updated_at`| datetime  | not null              |
## `items`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `shoe_id`   | integer   | not null, foreign key |
| `color`     | string    | not null              |
| `size`      | string    | not null              |
| `created_at`| datetime  | not null              |
| `updated_at`| datetime  | not null              |
* `shoe_id` references shoes
* index on `shoe_id`
## `cart_items`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `user_id`   | integer   | not null, foreign key |
| `item_id`   | string    | not null, foreign key |
* `user_id` references users
* `item_id` references items
* index on `user_id`