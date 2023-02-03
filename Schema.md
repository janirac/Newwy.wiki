# Postgres Database Schema

## `users`
| column name  | data type  | details  |
|---|---|---|
| `id`  | bigint  | not_null, primary key  | 
| `name`  | string  | not_null, indexed, unique  |
| `email`  | string  | not_null, indexed, unique  |
| `password_digest`  | string  | not_null   |
| `session_token`  | string  | not_null, indexed, unique  |
| `created_at`  | datetime  |  not_null |
| `updated_at`  | datetime  | not_null  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many cart_products`
* `has_many favorites_products`

## `products`
| column name  | data type  | details  |
|---|---|---|
| `id`  | bigint  | not_null, primary key  | 
| `name`  | string  | not_null, indexed, unique  |
| `price`  | float  | not_null, indexed  |
| `description`  | string  | not_null   |
| `created_at`  | datetime  |  not_null |
| `updated_at`  | datetime  | not_null  |

* index on `name, unique: true`
* index on `price`

## `favorites_products`
| column name  | data type  | details  |
|---|---|---|
| `id`  | bigint  | not_null, primary key  | 
| `product_id`  | bigint  | not_null, indexed, unique, foreign key  |
| `user_id`  | bigint  | not_null, indexed, unique, foreign key |
| `created_at`  | datetime  |  not_null |
| `updated_at`  | datetime  | not_null  |

* `product_id` references `products`
* `user_id` references `users`
* `has_one` user
* `has_one` product
* `belongs_to user`
* A favorite can only be added once per product per user. 

## `product_reviews`
| column name  | data type  | details  |
|---|---|---|
| `id`  | bigint  | not_null, primary key  | 
| `product_id`  | bigint  | not_null, indexed, unique, foreign key  |
| `user_id`  | bigint  | not_null, indexed, unique, foreign key |
| `rating`  | int  | not_null |
| `comment` | string | default empty |
| `image` | string | default empty  |
| `created_at`  | datetime  |  not_null |
| `updated_at`  | datetime  | not_null  |

* `product_id` references `products`
* `user_id` references `users`

## `cart_items`
| column name  | data type  | details  |
|---|---|---|
| `id`  | bigint  | not_null, primary key  | 
| `product_id`  | bigint  | not_null, indexed, unique  |
| `cart_id`  | bigint  | not_null, indexed, unique  |
| `created_at`  | datetime  |  not_null |
| `updated_at`  | datetime  | not_null  |

* index on `product_id, unique: true`
* index on `cart_id, unique: true`
* `has_one `cart`

## `cart`
| column name  | data type  | details  |
|---|---|---|
| `id`  | bigint  | not_null, primary key  | 
| `user_id`  | bigint  | not_null, indexed, unique  |
| `created_at`  | datetime  |  not_null |
| `updated_at`  | datetime  | not_null  |

* index on `user_id, unique: true`
* `has_many `cart_items`
* `user_id` references `users`