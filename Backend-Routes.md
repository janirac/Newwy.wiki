# Backend Routes
## HTML
* `Get /` - `StaticPagesController#root`
## API Endpoints
### `users` 
  * `POST /api/users` - sign up
### `session` 
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out
### `likes`
  * `POST /api/likes` - likes a product
  * `DELETE /api/likes/:id` - unlikes a product
