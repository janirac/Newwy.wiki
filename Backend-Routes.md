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
  * `POST /api/carts/` - user has a cart
### `products`
  * `GET /api/products/` - product index
  * `GET /api/products/:productId` - show product
  * `DELETE /api/products/:productId` - delete product
  * `POST /api/products/` - add a product
### `reviews` 
  * `GET /api/reviews` - get all reviews
  * `POST /api/reviews/new` - post a review
  * `GET /api/reviews/:reviewId/edit` - edit a review
  * `DELETE /api/reviews/:reviewId` - delete a review
  * `PATCH /api/reviews/:reviewId` - update a review
