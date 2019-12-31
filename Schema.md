# Database Schema

## `users`

| **Column Name** | **Data Type** | **Details** |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `username` | string | not null, unique, indexed |
| `email` | string | not null, unique, indexed |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `videos`

| **Column Name** | **Data Type** | **Details** |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `title` | string | not null, indexed |
| `owner_id` | integer | not null, indexed, foreign key |
| `views` | integer | not null, default: 0 |
| `description` | text | not null, default: 'No description' |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `owner_id` references `users`

## `likes`

| **Column Name** | **Data Type** | **Details** |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `liked` | boolean | not null |
| `user_id` | integer | not null, indexed, foreign key |
| `likeable_id` | integer | not null, indexed |
| `likeable_type` | string | not null, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `likes` will reference both `comments` and `videos` via `likeable_id` and `likeable_type`
* index on `[user_id, likeable_id, likeable_type], unique: true`

## `comments`

| **Column Name** | **Data Type** | **Details** |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `body` | string | not null |
| `user_id` | integer | not null, indexed, foreign key |
| `video_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `user_id` references `users`
* `video_id` references `videos`

## `channels`

| **Column Name** | **Data Type** | **Details** |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `owner_id` | integer | not null, indexed, foreign key, unique |
| `title` | string | not null, indexed |
| `description` | text | not null, default: 'No description' |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `owner_id` references `users`

## `subscriptions` 

| **Column Name** | **Data Type** | **Details** |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `subscriber_id` | integer | not null, indexed, foreign key, unique |
| `channel_id` | integer | not null, indexed, foreign key, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `subscriber_id` references `users`
* `channel_id` references `channels`
* index on `[:subscriber_id, :channel_id], unique: true`

## `playlists` 

| **Column Name** | **Data Type** | **Details** |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `user_id` | integer | indexed, foreign key |
| `title` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `user_id` references `users`

## `playlistings`

| **Column Name** | **Data Type** | **Details** |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `playlist_id` | integer | not null, indexed, foreign key |
| `video_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `playlist_id` references `playlists`
* `video_id` references `videos`

