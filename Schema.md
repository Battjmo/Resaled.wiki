# RESALED

## `User`

| **Column Name** | **Data Type** | **Detail** |
|------------ | --------- | -------- |
|`id`           | integer   | not null, primary key, indexed |
|`username`     | string    | not null, indexed, unique |
|`email`        | string    | not null                |
|`password_digest` | string | not null |
|`session_token` | string   | not null, indexed, unique |

- index on username, unique: true
- index on session_token, unique: true

## `Listing`

| **Column Name** | **Data Type** | **Detail** |
|------------ | --------- | -------- |
|`id`           | integer   | not null, primary key |
|`user_id`      | integer   | not null, indexed, foreign key |
|`title`        | string    | not null, indexed |
|`price`        | integer   | not null, indexed |
|`size`         | string    | not null, indexed |
|`type`         | string    | not null, indexed |
|`brand`        | string    | not null, indexed |
|`description`  | string    | not null          |

- user_id references users
- indices on user_id, title, price, size, type, brand

## `Likes`

| **Column Name** | **Data Type** | **Detail** |
|------------ | --------- | -------- |
| `id`          | integer   | not null, primary key |
| `user_id`     | integer   | not null, indexed, foreign key |
| `listing_id`  | integer   | not null, indexed, foreign key|

- user_id references users
- listing_id references listings
- index on [listing_id, :user_id], unique: true
- index on :user_id, unique: true