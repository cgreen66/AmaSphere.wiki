# Database Schema

## `users`
- **column name**: `id` | **data type**: bigint | **details**: not null, primary key
- **column name**: `username` | **data type**: string | **details**: not null, indexed, unique
- **column name**: `email` | **data type**: string | **details**: not null, indexed, unique
- **column name**: `password_digest` | **data type**: string | **details**: not null
- **column name**: `session_token` | **data type**: string | **details**: not null, indexed, unique
- **column name**: `created_at` | **data type**: datetime | **details**: not null
- **column name**: `updated_at` | **data type**: datetime | **details**: not null
- **index** on `username`, unique: true
- **index** on `email`, unique: true
- **index** on `session_token`, unique: true
- **associations**:
  - `has_many :cart_items`
  - `has_many :reviews`
  - `has_many :lists`

## `products`
- **column name**: `id` | **data type**: bigint | **details**: not null, primary key
- **column name**: `name` | **data type**: string | **details**: not null
- **column name**: `description` | **data type**: text | **details**: not null
- **column name**: `price` | **data type**: decimal | **details**: not null
- **column name**: `category_id` | **data type**: integer | **details**: indexed, foreign key
- **column name**: `created_at` | **data type**: datetime | **details**: not null
- **column name**: `updated_at` | **data type**: datetime | **details**: not null
- **index** on `category_id`
- **associations**:
  - `belongs_to :category`
  - `has_many :reviews`
  - `has_many :cart_items`

## `categories`
- **column name**: `id` | **data type**: bigint | **details**: not null, primary key
- **column name**: `name` | **data type**: string | **details**: not null
- **associations**:
  - `has_many :products`

## `reviews`
- **column name**: `id` | **data type**: bigint | **details**: not null, primary key
- **column name**: `product_id` | **data type**: integer | **details**: not null, foreign key
- **column name**: `user_id` | **data type**: integer | **details**: not null, foreign key
- **column name**: `rating` | **data type**: integer | **details**: not null
- **column name**: `comment` | **data type**: text | **details**:
- **column name**: `created_at` | **data type**: datetime | **details**: not null
- **column name**: `updated_at` | **data type**: datetime | **details**: not null
- **index** on `product_id`
- **index** on `user_id`
- **associations**:
  - `belongs_to :product`
  - `belongs_to :user`

## `cart_items`
- **column name**: `id` | **data type**: bigint | **details**: not null, primary key
- **column name**: `product_id` | **data type**: integer | **details**: not null, foreign key
- **column name**: `user_id` | **data type**: integer | **details**: not null, foreign key
- **column name**: `quantity` | **data type**: integer | **details**: not null
- **column name**: `created_at` | **data type**: datetime | **details**: not null
- **column name**: `updated_at` | **data type**: datetime | **details**: not null
- **index** on `product_id`
- **index** on `user_id`
- **associations**:
  - `belongs_to :product`
  - `belongs_to :user`

## `lists`
- **column name**: `id` | **data type**: bigint | **details**: not null, primary key
- **column name**: `user_id` | **data type**: integer | **details**: not null, foreign key
- **column name**: `name` | **data type**: string | **details**: not null
- **column name**: `created_at` | **data type**: datetime | **details**: not null
- **column name**: `updated_at` | **data type**: datetime | **details**: not null
- **index** on `user_id`
- **associations**:
  - `belongs_to :user`
