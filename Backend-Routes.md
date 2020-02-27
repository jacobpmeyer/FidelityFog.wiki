## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns info of user matching id
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `tracks`
* `GET /api/tracks` - returns all tracks
* `GET /api/tracks/:id` - returns single track
* `POST /api/tracks` - uploads track
* `PUT /api/tracks/:id` - edits track information
* `DELETE /api/tracks/:id` - deletes track
### `comments` 
* `GET /api/tracks/:id/comments` - returns comments of the track matching id
* `POST /api/comments` - creates comment on the track matching id
* `PUT /api/comments/:id` - edits comment
* `DELETE /api/comments/:id` - deletes comment