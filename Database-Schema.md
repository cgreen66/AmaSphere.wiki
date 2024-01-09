## `users`
| column name      | data type | details                       |
|------------------|-----------|-------------------------------|
| `id`             | integer   | not null, primary key         |
| `first_name`     | string    | not null                      |
| `last_name`      | string    | not null                      |
| `email`          | string    | not null, indexed, unique     |
| `password_digest`| string    | not null                      |
| `session_token`  | string    | not null, indexed, unique     |
| `created_at`     | datetime  | not null                      |
| `updated_at`     | datetime  | not null                      |
- **index** on `email`, unique: true
- **index** on `session_token`, unique: true
- **associations**:
  - `has_many :cart_items`
  - `has_many :reviews`
  - `has_many :lists`

## `products`
| column name      | data type | details                       |
|------------------|-----------|-------------------------------|
| `id`             | integer   | not null, primary key         |
| `name`           | string    | not null                      |
| `description`    | text      | not null                      |
| `price`          | decimal   | not null                      |
| `category`       | string    | not null                      |
| `brand`          | string    |                               |
| `dimensions`     | string    |                               |
| `weight`         | string    |                               |
| `created_at`     | datetime  | not null                      |
| `updated_at`     | datetime  | not null                      |
- **associations**:
  - `has_many :reviews`
  - `has_many :cart_items`

## `reviews`
| column name      | data type | details                       |
|------------------|-----------|-------------------------------|
| `id`             | integer   | not null, primary key         |
| `product_id`     | integer   | not null, foreign key         |
| `user_id`        | integer   | not null, foreign key         |
| `title`          | string    |                               |
| `rating`         | integer   | not null                      |
| `comment`        | text      |                               |
| `created_at`     | datetime  | not null                      |
| `updated_at`     | datetime  | not null                      |
- **index** on `product_id`
- **index** on `user_id`, unique: true (composite index with `product_id`)
- **associations**:
  - `belongs_to :product`
  - `belongs_to :user`

## `cart_items`
| column name      | data type | details                       |
|------------------|-----------|-------------------------------|
| `id`             | integer   | not null, primary key         |
| `product_id`     | integer   | not null, foreign key         |
| `user_id`        | integer   | not null, foreign key         |
| `quantity`       | integer   | not null                      |
| `created_at`     | datetime  | not null                      |
| `updated_at`     | datetime  | not null                      |
- **index** on `product_id`
- **index** on `user_id`
- **associations**:
  - `belongs_to :product`
  - `belongs_to :user`

## `lists`
| column name      | data type | details                       |
|------------------|-----------|-------------------------------|
| `id`             | integer   | not null, primary key         |
| `user_id`        | integer   | not null, foreign key         |
| `name`           | string    | not null                      |
| `created_at`     | datetime  | not null                      |
| `updated_at`     | datetime  | not null                      |
- **index** on `user_id`
- **associations**:
  - `belongs_to :user`
