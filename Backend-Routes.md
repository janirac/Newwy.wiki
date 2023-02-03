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
### `cart` 
  * `POST /api/carts/`
### `products`
  * `GET /api/products/`
  * `GET /api/products/:productId`
  * `DELETE /api/products/:productId`
  * `POST /api/products/`
### `reviews` 
  * `GET /api/reviews`
  * `POST /api/reviews`
  * `GET /api/reviews/:reviewId/edit`
  * `DELETE /api/reviews/:reviewId`
  * `PATCH /api/reviews/:reviewId`
