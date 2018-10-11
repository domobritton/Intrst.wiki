# Database Schema

## `Users`
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key|
| `username` | string | not null, indexed|
| `email` | string | not null, indexed, unique|
| `firstname` | string |  |
| `lastname` | string |  |
| `image_url` | string |  |
| `password_digest` | string | not null|
| `session_token` | string | not null, indexed, unique|
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|

* index on `username, unique: true`
* index on `session_token, unique: true` 

## `Pins`
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key|
| `comment` | text |  |
| `url` | string |  |
| `author_id` | integer | not null, indexed, foreign key|
| `board_id` | integer | not null, indexed, foreign key|
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|

* `author_id` references `users`
* `board_id` references `boards`
* index on `[:board_id, :author_id], unique: true`
* index on `:author_id, unique: true`
* `image_url's stored on ActiveStorage AWS S3`

## `Boards`
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key|
| `title` | string | not null, indexed |
| `author_id` | integer | not null, indexed, foreign key|
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|

* index on `:author_id, unique: true`
* index on `:title`
* `author_id` references `users`

## `Connections`
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary key |
| `follower_id` | integer | not null, indexed |
| `followed_id` | integer | not null, indexed |
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|

* index on `follower_id`
* index on `followed_id`
* index on `[follower_id, followed_id], unique: true` 