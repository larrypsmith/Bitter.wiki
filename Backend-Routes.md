## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users/:id` - returns a user and his/her checkin
* `POST /api/users` - signs up a user

### `session`

* `POST /api/session` - logs in a user
* `DELETE /api/session` - logs out a user

### `breweries`

* `GET /api/breweries` - returns all breweries
* `GET /api/breweries/:id` - returns a brewery and its beers

### `checkins`

* `GET /api/checkins` - returns limited quantity of checkins from all users
* `POST /api/checkins` - creates a checkin
* `PATCH /api/checkins/:id` - edit a checkin
* `DELETE /api/checkins/:id` - destroys a checkin