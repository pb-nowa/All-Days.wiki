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
| `updated_at`    | datetime  | not null                  |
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
* `shoe_id` references `shoes`
* index on `shoe_id`
## `carts`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `user_id`   | integer   | foreign key           |
| `status`    | string    | not null, foreign key |
| `created_at`| datetime  | not null              |
| `updated_at`| datetime  | not null              |
* user_id may be null to allow logged-out users to still add items to a cart
## `cart_items`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `cart_id`   | integer   | not null, foreign key |
| `item_id`   | string    | not null, foreign key |
| `quantity`  | integer   | not null              |
| `created_at`| datetime  | not null              |
| `updated_at`| datetime  | not null              |
* `cart_id` references `carts`
* `item_id` references `items`
* index on `user_id`