## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users/:id` - returns info for user's profile page
* `POST /api/users` - sign up

### `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `breweries`

* `GET /api/breweries` - returns all breweries
* `GET /api/breweries/:id` - returns a single brewery

### `checkins`

* `GET /api/checkins` - returns relevant checkins for global feed page, user profile
* `GET /api/checkins/:id` - returns checkin
* `POST /api/checkins` - creates a checkin
* `PATCH /api/checkins/:id` - edit a checkin
* `DELETE /api/checkins/:id` - destroy a checkin