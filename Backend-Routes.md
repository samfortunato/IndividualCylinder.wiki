# Backend Routes

## HTML

* `GET / StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users`
  * Display users (filter on search)
* `POST /api/users`
  * Create new user

### `session`

* `POST /api/session`
  * Login
* `DELETE /api/session`
  * Logout

### `videos`

* `GET /api/videos`
  * Returns videos (filter on search, playlists, displaying video info badges, etc.)
* `GET /api/videos/:id`
  * Gets specified video
* `POST /api/videos`
  * Uploads a video
* `PATCH /api/videos/:id`
  * Edits specified video info (but not video file URL itself)
* `DELETE /api/videos/:id`
  * Delete specified video

### `likes`

* `GET /api/likes` (?)
  * Get all likes (filterable?)
* `POST /api/likes/:id` (?)
  * "Like"/"dislike" a video/comment
* `DELETE /api/likes/:id` (?)
  * "Unlike"/"Un-dislike" a video/comment

### `subscriptions`

* `POST /api/subscriptions`
  * Subscribe to a channel
* `DELETE /api/subscriptions`
  * Unsubscribe from a channel

### `channels`

* `GET /api/channels/:id`
  * Get channel info
* `POST /api/channels`
  * Create a channel (happens automatically for each user upon sign-up)
* `PATCH /api/channels:id`
  * Edit channel info (channel banner image, featured channels)

### `playlists`

* `GET /api/playlists/:id`
  * Get specified playlist
* `POST /api/playlists`
  * Create a playlist
* `PATCH /api/playlists`
  * Edit/add to a playlist
* `DELETE /api/playlist/:id`
  * Delete a playlist