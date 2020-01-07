## API Endpoints
## `session`
* `POST /session` - sign in
* `DELETE /session` - sign out

### `users`
* `GET /api/users/:id` - returns user information for a given user
* `POST /api/users` - signs up a user

### `tracks`
* `GET /api/tracks` - returns all tracks (track name, artist, length, likes)
* `GET /api/tracks/:id` - returns all info for a given track
* `POST /api/tracks` - upload a track
* `PATCH /api/tracks/:id` - edit a given track (except for mp3 file)
* `DELETE /api/tracks/:id` - delete a given track

### `likes`
* `POST /api/:track_id/likes` - likes a track
* `DELETE /api/:track_id/likes` - deletes a track

### `comments`
* `POST /api/:track_id/comments` - adds a comment to a given track
* `DELETE /api/:track_id/comments` - deletes a comment from a given track


