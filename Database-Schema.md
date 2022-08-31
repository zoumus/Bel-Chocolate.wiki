
# Postgres Database Schema

## `users`
| column name       | data type | details                  |
|-------------------|-----------|--------------------------|
| `id`              | bigint    | not null, primary key    |
| `first_name`      | string    | not null                 |
| `last_name`       | string    | not null                 |
| `email`           | string    | not null, indexed unique |
| `session_token`   | string    | not null, indexed unique |
| `password_digest` | string    | not null                 |
| `created_at`      | datetime  | not null                 |
| `updated_at`      | datetime  | not null                 |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has many cart_items`
* `has many reviews`
* `has_many helpful_reviews`


## `cart_items`
| column name   | data type | details                              |
|---------------|-----------|--------------------------------------|
| `id`          | bigint    | not null, primary key                |
| `user_id`     | bigint    | not null, indexed, foreign key       |
| `product_id`  | bigint    | not null, indexed, foreign key       |
| `price`       | bigint    | not null                             |
| `quantity`    | bigint    | not null                             |
| `created_at`  | datetime  | not null                             |
| `updated_at`  | datetime  | not null                             |

* `user_id` references `users`
* index on `user_id`
* `product_id` references `products`
* `belongs to user`
* `belongs to product`

## `products`
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | bigint    | not null, primary key |
| `name`            | string    | not null, unique      |
| `price`           | float     | not null              |
| `category`        | string    |                       |
| `body`            | text      |                       |
| `description`     | text      |                       |
| `product_details` | text      |                       |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

* `has_many reviews`
* `has_many cart_items`


## `reviews`
| column name   | data type | details                            |
|---------------|-----------|------------------------------------|
| `id`          | bigint    | not null, primary key              |
| `user_id`     | bigint    | not null indexed, foreign key      |
| `product_id`  | bigint    | not null indexed, foreign key      |
| `rating`      | bigint    | not null                           |
| `body`        | text      | not null                           |
| `title`       | string    | not null                           |
| `updated_at`  | datetime  | not null                           |
| `created_at`  | datetime  | not null                           |

* `user_id` references `users`
* `product_id` references `teas`
* `belongs_to user`
* `belongs_to product`
* `has_many helpful_reviews`

## `categories`
| column name   | data type | details                            |
|---------------|-----------|------------------------------------|
| `id`          | bigint    | not null, primary key              |
| `name`        | string    | not null                           |
| `product_id`  | bigint    | not null, indexed, foreign key     |
| `created_at`  | date time | not null                           |
| `updated_at`  | datetime  | not null                           |

* `product_id` references `products`
* `belongs_to product`

## `helpful_reviews`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | bigint    | not null, primary key |
| user_id     | bigint    | not null, indexed     |
| review_id   | bigint    | not null, indexed     |
| helpful     | boolean   | default false         |
| quantity    | bigint    | not null              |
| created_at  | datetimr  | not null              |

* `user_id` references `users`
* `review_id` references `reviews`
* `belongs_to users`
* `belongs_to reviews`


