## `users`

|Column Name|Data Type|Details|
| :------------- | :---------- | :----------- |
| id | integer | primary key |
| `first_name` | string | not null, indexed |
| `last_name` | string | not null, indexed |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


***


## `friends`

|Column Name|Data Type|Details|
| :------------- | :---------- | :----------- |
| `id` | integer | primary key |
| `friend_a_id` | integer | not null, indexed |
| `friend_b_id` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`friend_a_id` and `friend_b_id` refer to the `users` table

***

## `posts`

|Column Name|Data Type|Details|
| :------------- | :---------- | :----------- |
| `id` | integer | primary key |
| `body` | string | not null |
| `image_url` | string | |
| `author_id` | integer | not null, indexed |
| `wall_id` | integer | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`author_id` and `wall_id` refer to the `users` table

***

## `comments`

|Column Name|Data Type|Details|
| :------------- | :---------- | :----------- |
| `id` | integer | primary key |
| `body` | string | not null |
| `author_id` | integer | not null, indexed |
| `commentable_type` | string | not null |
| `commentable_id` | integer | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`author_id` refers to the `users` table

***

## `reactions`

|Column Name|Data Type|Details|
| :------------- | :---------- | :----------- |
| `id` | integer | primary key |
| `emoji_type` | string | not null |
| `reactor_id` | integer | not null, indexed |
| `reactable_type` | string | not null |
| `reactable_id` | integer | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

`reactor_id` refers to the `users` table
