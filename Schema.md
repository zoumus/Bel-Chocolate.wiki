
# Postgres Database Schema

## users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| session_token   | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## cart_items
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | bigint    | not null, primary key     |
| user_id     | bigint    | not null, indexed, unique |
| product_id  | bigint    | not null                  |
| quantity    | bigint    | not null                  |
| updated_at  | datetime  | not null                  |
| created_at  | datetime  | not null                  |

## products
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | bigint    | not null, primary key |
| name            | string    | not null, unique      |
| price           | float     | not null              |
| category        | string    |                       |
| body            | text      |                       |
| description     | text      |                       |
| product_details | text      |                       |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

## reviews
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | bigint    | not null, primary key |
| user_id     | bigint    | not null unique       |
| product_id  | bigint    | not null unique       |
| rating      | bigint    | not null              |
| body        | text      |                       |
| date        | bigint    | not null              |
| updated_at  | datetime  | not null              |
| created_at  | datetime  | not null              |

## payement_details
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | bigint    | not null, primary key |
| user_id      | bigint    | not null unique       |
| product_name | string    | not null unique       |
| balance      | float     | not null              |
| payment_type | string    | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |