# RESALED

## User

| `Column Name` | `Data Type` | `Details` |
|------------ | --------- | -------- |
|id           | integer   | not null, primary key, indexed |
|username     | string    | not null, indexed, unique |
|email        | string    | not null                |
|photo_url    | string    |                         |
|password_digest | string | not null |
|session_token | string   | not null, indexed, unique |

## Listing

| `Column Name` | `Data Type` | `Details` |
|------------ | --------- | -------- |
|id           | integer   | not null, primary key |
|user_id      | integer   | not null, indexed |
|title        | string    | not null, indexed |
|price        | integer   | not null, indexed |
|size         | string    | not null, indexed |
|type         | string    | not null, indexed |
|brand        | string    | not null, indexed |
|description  | string    | not null          |
|photo_urls   | string    |                   |

## Likes

| `Column Name` | `Data Type` | `Details` |
|------------ | --------- | -------- |
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, indexed |
| listing_id  | integer   | not null, indexed |

## Comment

| `Column Name` | `Data Type` | `Details` |
|------------ | --------- | -------- |
|id           | integer   | not null, primary key |
|body         | string    | not null |
|userid       | integer   | not null, indexed |
|listingid    | integer   |not null, indexed |
