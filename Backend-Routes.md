### Backend Routes

## HTML

- `GET /` - `StaticPagesController#root`

## API Endpoints
`users`

- `GET /api/user/:id` - returns the user's profile page if logged in
- `POST /api/users` - sign up

`session`

- `GET /api/session` - restore session
- `POST /api/session` - login
- `DELETE /api/session` - logout

`animals`

- `GET /api/animals` - returns all the animals (can be filtered by other columns)
- `GET /api/animal/:id` - return specific animal

`organizations`

- `GET /api/organizations` - return all organizations
- `GET /api/organizations/:id` - return specific organization

`favorites`

- `GET /api/user/:id/favorites` - return all favorited animals when logged in
- `POST /api/favorites` - favorite an animal
- `DELETE /api/favorites/:id` - unfavorite an animal
