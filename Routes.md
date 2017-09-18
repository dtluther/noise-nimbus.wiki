## API Endpoints

### `users`
* `GET api/users/:id` - returns a user

### `tracks`
* Do not need a `GET api/tracks` because tracks are shown on User show page (`GET api/users/:id`)
* `GET api/tracks/:id` - returns a track
* `POST api/tracks` - uploads a track
* `PATCH api/tracks/:id` - edits track info (only available to `current_user`)
* `DELETE api/tracks/:id` - deletes a track (only via `current_user`)

### `comments`
* `GET api/comments/:id` - returns a comments
* `POST api/comments` - posts a comment
* `PATCH api/tracks/:id` - edits a comment (only available to `current_user`)
* `DELETE api/tracks/:id` - deletes a track (only available to `current_user`)

-------------

## Frontend Routes
* `/`
* `/login`
* `/signup`
* `/stream`
* `/users/:username` - user profile
* `/tracks/:id` - track info (including comments)
* `/upload` - upload track
* Both edit and delete show render on the `/tracks/:id` page
