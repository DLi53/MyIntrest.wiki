

## HTML
* GET / - StaticPagesController#root

## API Endpoints

### `users`
* `GET /api/users/:id` - returns the user information of displayed boards and pins
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - edit current user's profile

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `boards`
* `GET /api/boards/:id` - returns board
* `POST /api/boards` - creates a board
* `PATCH /api/boards/:id` - edit a board
* `DELETE /api/boards/:id` - remove a pin

### `pins`
* `GET /api/pins/:id` - returns pin
* `POST /api/pins` - creates a pin
* `PATCH /api/pins/:id` - edit a pin
* `DELETE /api/pins/:id` - remove a pin
