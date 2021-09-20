## `users`

| column name | data type | details |
| --------------- | --------------- | --------------- |
| `id` | integer | not null, primary key |
| `email` | string | not null, indexed, unique |
| `name` | string | not null, indexed |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `about` | text |  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `email, unique: true`
* index on `name`
* index on `session_token, unique: true`

## `songs`

| column name | data type | details |
| --------------- | --------------- | --------------- |
| `id` | integer | not null, primary key |
| `title` | string | not null |
| `key` | text | not null |
| `chord_progression` | array | not null |
| `soongwriter_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `songwriter_id`
* `songwriter_id` belongs to `users`

## `saves`

| column name | data type | details |
| --------------- | --------------- | --------------- |
| `id` | integer | not null, primary key |
| `saver_id` | integer | not null, indexed, foreign key |
| `saved_song_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `saver_id`
* index on `saved_song_id`
* `saver_id` belongs to `users`
* `saved_song_id` belongs to `songs`

## `likes`

| column name | data type | details |
| --------------- | --------------- | --------------- |
| `id` | integer | not null, primary key |
| `liker_id` | integer | not null, indexed, foreign key |
| `liked_song_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `liker_id`
* index on `liked_story_id`
* `liker_id` belongs to `users`
* `liked_item_id` belongs to either `stories` or `songs`

## `peer-reviews`

| column name | data type | details |
| --------------- | --------------- | --------------- |
| `id` | integer | not null, primary key |
| `body` | text | not null |
| `reviewer_id` | integer | not null, indexed, foreign key |
| `parent_song_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `reviewer_id`
* index on `parent_song_id`
* `reviewer_id` belongs to `users`
* `parent_song_id` belongs to `songs`

## `follows`

| column name | data type | details |
| --------------- | --------------- | --------------- |
| `id` | integer | not null, primary key |
| `follower_id` | integer | not null, indexed, foreign key |
| `followed_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* index on `follower_id`
* index on `followed_id`
* `follower_id` belongs to `users`
* `followed_id` belongs to `users`
