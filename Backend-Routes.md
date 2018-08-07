# BACKEND ROUTES

## HTML
- `GET / StaticPagesController#root`

## API ENDPOINTS
### users
- `GET /api/users` - return user information with their listings, used for search and profile pages
- `POST /api/users` - Sign Up

### session
- `POST /api/session` - login
- `DELETE /api/session` - logout

### listings
- `GET /api/listings` - returns relevant listings
- `GET /api/listings/:id` - returns listing
- `POST /api/listings` - create a listing
- `PATCH /api/listings/:id` - edit a listing
- `DELETE /api/listings/:id` - delete a listing

### likes
- `POST /api/listings/:id/likes` - like a listing
- `DELETE /api/listings/:id/likes` - unlike a listing
