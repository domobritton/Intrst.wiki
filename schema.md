# Database Schema

## `Users`
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary Key|
| `username` | string | not null, indexed|
| `email` | string | not null, indexed, unique|
| `password_digest` | string | not null|
| `session_token` | string | not null, indexed, unique|
| `following_id` | integer | not null, indexed, foreign key|
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|

* index on `username, unique: true`
* index on `session_token, unique: true` 

## `Pins`
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary Key|
| `user_id` | integer | not null, indexed, foreign key|
| `board_id` | integer | not null, indexed, foreign key|
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|

* `user_id` references `users`
* `board_id` references `boards`
* index on `[:board_id, :user_id], unique: true`
* index on `:user_id, unique: true`

## `Boards`
| Column Name | Data Type | Details |
| ----------- | --------- | ------- |
| `id` | integer | not null, primary Key|
| `user_id` | integer | not null, indexed, foreign key|
| `created_at` | datetime | not null|
| `updated_at` | datetime | not null|

* `user_id` references `users`