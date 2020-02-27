## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/user/:id` - returns info for user's profile page
* `POST /api/users` - sign up

### `session`

* `POST` - log in
* `DELETE` - log out

### `checkins`

* `GET /api/checkins` - returns relevant checkins for global feed page, user profile
* `GET /api/checkins/:id` - returns checkin
* `POST /api/checkins` - creates a checkin
* `PATCH /api/checkins/:id` - edit a checkin
* `DELETE /api/checkins/:id` - destroy a checkin


