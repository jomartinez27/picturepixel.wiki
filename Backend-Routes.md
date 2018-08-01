## HTML
* `GET StaticPagesController#root`

## API Endpoints
### `Users`
* `GET /api/users` - returns the user info and photos user posted
* `POST api/users` - sign up
* `DELETE api/users` - delete account

### `Session`
* `POST api/session` - sign in
* `DELETE api/session` - sign out

### `Photos`
* `GET api/photos` - shows photos that are filtered by data/params
* `GET api/photos/photo_id` - shows photo filtered by id
* `POST api/photos` - create a new photo
* `PATCH api/photos/photo_id` - edit title and/or body of photo
* `DELETE api/photos/photo_id` - delete photo

### `Likes`
* `POST api/photos/photo_id/likes` - like a current photo
* `DELETE api/photos/photo_id/likes` - unlike a current photo

### `Comments`
* `POST api/photos/photo_id/comment` - comment on a current photo
* `DELETE api/photos/photo_id/comment` - delete comment on a current photo
  

