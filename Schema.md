BROILED

User

| `Column Name` | `Data Type` | `Details` |
|------------ | --------- | -------- |
|id           | integer   | not null, primary key |
|username     | string    | not null, indexed, unique |
|password_digest | string | not null |
|session_token | string | not null, indexed, unique |

Listing

| `Column Name` | `Data Type` | `Details` |
|------------ | --------- | -------- |
|id           | integer   | not null, primary key |
|title        | string    | not null, indexed |
|type / brand | string    | not null, indexed |
|description  | string    | not null |
|price        | integer   |not null, indexed|

Comment

| `Column Name` | `Data Type` | `Details` |
|------------ | --------- | -------- |
|id           | integer   | not null, primary key |
|body         | string    | not null |
|userid       | integer   | not null, indexed |
|listingid    | integer   |not null, indexed |
