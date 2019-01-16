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