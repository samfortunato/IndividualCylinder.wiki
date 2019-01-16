## `users`

| Column Name         | Data Type | Details                   |
|---------------------|-----------|---------------------------|
| id                  | integer   | not null, primary key     |
| username            | string    | not null, indexed, unique |
| email               | string    | not null, indexed, unique |
| password_digest     | string    | not null, indexed         |
| session_token       | string    | not null, indexed, unique |
| profile_picture_url | string    | url to image              |
| created_at          | datetime  | not null                  |
| updated_at          | datetime  | not null                  |

## `videos`

| Column Name    | Data Type | Details                                   |
|----------------|-----------|-------------------------------------------|
| id             | integer   | not null, primary key                     |
| title          | string    | not null, indexed                         |
| description    | text      |                                           |
| video_file_url | string    | not null, indexed; url to video file      |
| video_page_url | string    | not null, indexed; url to video page      |
| uploader_id    | integer   | not null, indexed, foreign key (to users) |
| category_id    | integer   | indexed, foreign key (to categories)      |
| views          | integer   | not null, indexed                         |
| likes          | integer   | not null                                  |
| dislikes       | integer   | not null                                  |
| num_plays      | integer   | not null                                  |
| captions_url   | string    | url to captions file                      |
| record_date    | datetime  |                                           |
| license        | string    |                                           |
| language       | string    |                                           |
| allow_embed    | boolean   | default: true                             |
| created_at     | datetime  | not null                                  |
| updated_at     | datetime  | not null                                  |

## `categories`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## `video_likes`

| Column Name     | Data Type | Details                                      |
|-----------------|-----------|----------------------------------------------|
| id              | integer   | not null, primary key                        |
| user_id         | integer   | not null, foreign key (to users)             |
| video_id        | integer   | not null, foreign key (to videos)            |
| video_was_liked | boolean   | not null; true === liked, false === disliked |
| created_at      | datetime  | not null                                     |
| updated_at      | datetime  | not null                                     |

## `comment_likes`

| Column Name       | Data Type | Details                                      |
|-------------------|-----------|----------------------------------------------|
| id                | integer   | not null, primary key                        |
| user_id           | integer   | not null, foreign key (to users)             |
| comment_id        | integer   | not null, foreign key (to comments)          |
| comment_was_liked | boolean   | not null; true === liked, false === disliked |
| created_at        | datetime  | not null                                     |
| updated_at        | datetime  | not null                                     |

## `comments`

| Column Name | Data Type | Details                                    |
|-------------|-----------|--------------------------------------------|
| id          | integer   | not null, primary key                      |
| reply_id    | integer   | foreign key (to comments)                  |
| user_id     | integer   | not null, indexed, foreign key (to users)  |
| video_id    | integer   | not null, indexed, foreign key (to videos) |
| body        | text      | not null                                   |
| upvotes     | integer   | not null                                   |
| downvotes   | integer   | not null                                   |
| created_at  | datetime  | not null                                   |
| updated_at  | datetime  | not null                                   |

## `channels`

| Column Name     | Data Type | Details                                   |
|-----------------|-----------|-------------------------------------------|
| id              | integer   | not null, primary key                     |
| owner_id        | integer   | not null, indexed, foreign key (to users) |
| description     | text      |                                           |
| channel_art_url | string    | channel banner art URL                    |
| created_at      | datetime  | not null                                  |
| updated_at      | datetime  | not null                                  |

## `featured_channels`

_(joins table: channels/channels)_

Channels can "feature" (link to) other channels on their channel page.

| Column Name         | Data Type | Details                                      |
|---------------------|-----------|----------------------------------------------|
| id                  | integer   | not null, primary key                        |
| host_channel_id     | integer   | not null, indexed, foreign key (to channels) |
| featured_channel_id | integer   | not null, indexed, foreign key (to channels) |
| created_at          | datetime  | not null                                     |
| updated_at          | datetime  | not null                                     |

## `subscriptions`

_(joins table: users/channels)_

| Column Name | Data Type | Details                                      |
|-------------|-----------|----------------------------------------------|
| id          | integer   | not null, primary key                        |
| user_id     | integer   | not null, indexed, foreign key (to users)    |
| channel_id  | integer   | not null, indexed, foreign key (to channels) |
| created_at  | datetime  | not null                                     |
| updated_at  | datetime  | not null                                     |

## `playlists`

| Column Name | Data Type | Details                                   |
|-------------|-----------|-------------------------------------------|
| id          | integer   | not null, primary key                     |
| creator_id  | integer   | not null, indexed, foreign key (to users) |
| created_at  | datetime  | not null                                  |
| updated_at  | datetime  | not null                                  |

## `playlist_videos`

_(joins table: playlists/videos)_

| Column Name | Data Type | Details                                       |
|-------------|-----------|-----------------------------------------------|
| id          | integer   | not null, primary key                         |
| playlist_id | integer   | not null, indexed, foreign key (to playlists) |
| video_id    | integer   | not null, indexed, foreign key (to videos)    |
| created_at  | datetime  | not null                                      |
| updated_at  | datetime  | not null                                      |