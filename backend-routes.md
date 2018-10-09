## `users`
* `GET /api/users` - returns the user information of displayed boards and user connections
* `POST /api/users` - sign up
* `PATCH /api/users/:user_id` - update user profile
## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
## `pins`
* `POST /api/pins` - creates a pin
* `DELETE /api/pins/:id` - remove a pin
## `boards`
* `GET /api/boards` - returns relevant boards (filtered by data/params)
* `POST /api/boards` - creates a board
* `PATCH /api/boards/:board_id` - update a board
* `DELETE /api/boards/:board_id` - delete a board