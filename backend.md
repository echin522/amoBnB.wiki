# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `listings`
+ `GET /api/listings` - returns relevant listings (filtered by `data`/`params`)
+ `GET /api/listings/:id` - returns listing
+ `POST /api/listings` - creates a listing
+ `PATCH /api/listings/:id` - edit a listing
+ `DELETE /api/listings/:id` - remove a listing

### `reservations`
+ `GET /api/listings/:id` - returns a reservation
+ `POST /api/reservations` - makes a reservation
+ `PATCH /api/listings/:id` - edit a reservation
+ `DELETE /api/reservations/:id` - cancels a reservation
