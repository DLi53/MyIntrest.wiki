


### `users`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `username`        |  string   | not null, indexed, unique |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

belongs to: 
- Followee

has many:
- images uploaded
- boards created
- boards followed


### `images` 

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `uploader_id`  |  integer  | not null, indexed |
| `title`  |  string  | not null  |
| `description`  |  string  |   |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `uploader_id` references `users`

belongs to: 
- uploader
- board pinned

has many:
- comments


### `boards`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `owner_id`  |  integer  | not null, indexed |
| `follower_id`  |  integer  | not null, indexed |
| `title`  |  string  | not null  |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- `owner_id` references `users`

belongs to: 
- owner

has many:
- images pinned
- boards created
- followers

### `pins` 

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `image_id`  |  integer  | not null, indexed |
| `board_id`  |  integer  |  |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `pin_id` references `images`
- `board_id` references `board`

belongs to: 
- board

has many:
- images pinned


### `comments` 

| column name  | data type | details                        |
| :----------- | :-------: | :----------------------------- |
| `id`         |  integer  | not null, primary key          |
| `commenter_id`  |  integer  | not null, indexed |
| `pin_id`  |  integer  | not null, indexed |
| `description`  |  string  |  not null |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

- `user_id` references `users`
- `pin_id` references `pin`

belongs to: 
- commenter
- image



### `follows`

| column name  | data type | details               |
| :----------- | :-------: | :-------------------- |
| `id`         |  integer  | not null, primary key |
| `follower_id`  |  integer  | indexed, foreign key |
| `followee_id`  |  integer  | indexed, foreign key |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

- `follower_id` references `users`
- `followee_id` references `users`

belongs to: 
- followee

has many:
- followers


### `active storage`
AWS