# Database Schema

## `users`

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `username` | string | not null, unique, indexed |
| `email` | string | not null, unique, indexed |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `profile_pic_url` | string | --- |
| `timestamps` | datetime | not null |

## `videos`

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `title` | string | not null, indexed |
| `url` | string | not null, indexed |
| `owner_id` | integer | not null, indexed, foreign key |
| `views` | integer | not null, default: 0 |
| `description` | text | --- |
| `thumbnail_pic_url` | string | --- |
| `timestamps` | datetime | not null |

* `index on[:owner_id, :url], unique: true`

## `likes`

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `liked` | boolean | not null |
| `user_id` | integer | not null, indexed, foreign key |
| `video_id` | integer | indexed, foreign key |
| `comment_id` | integer | indexed, foreign key |
| `timestamps` | datetime | not null |

* `index on[:user_id, :video_id], unique: true`
* `index on[:user_id, :comment_id], unique: true`
  - I haven't tried this, but I want a combo index on both so a user cannot like/dislike a video or comment 
   twice.

## `comments`

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `body` | string | not null |
| `user_id` | integer | not null, indexed, foreign key |
| `video_id` | integer | not null, indexed, foreign key |
| `timestamps` | datetime | not null |

## `channels`

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `owner_id` | integer | not null, indexed, foreign key |
| `description` | text | --- |
| `timestamps` | datetime | not null |

## `subscriptions` 

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `channel_id` | integer | not null, indexed, foreign key |
| `timestamps` | datetime | not null |

* `index on[:user_id, :channel_id], unique: true`

## `playlists` 

| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `video_id` | integer | not null, indexed, foreign key |
| `user_id` | integer | not null, indexed, foreign key |
| `channel_id` | integer | indexed, foreign key |
| `timestamps` | datetime | not null |

* A person should be able to have their own personal playlists, channels can have playlists as well.
