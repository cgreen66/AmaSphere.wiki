## Backend Routes

### HTML
- `GET /` - `StaticPagesController#frontendIndex`
  - Serves the entry point to the React frontend.

### API Endpoints

#### Users
- `GET /api/users` - Fetch user data.
- `POST /api/users` - Sign up a new user.

#### Session
- `GET /api/session` - Restore session.
- `POST /api/session` - Log in.
- `DELETE /api/session` - Log out.

#### Products
- `GET /api/products` - Fetch all products.
- `GET /api/products/:id` - Fetch single product details.
- `POST /api/products` - Create new product (admin only).
- `PATCH /api/products/:id` - Update product (admin only).
- `DELETE /api/products/:id` - Delete product (admin only).

#### Reviews
- `GET /api/reviews` - Fetch all reviews for a product.
- `POST /api/reviews` - Create new review.
- `PATCH /api/reviews/:id` - Edit a review.
- `DELETE /api/reviews/:id` - Delete a review.

#### Cart Items
- `GET /api/cart_items` - Fetch items in user's cart.
- `POST /api/cart_items` - Add item to cart.
- `PATCH /api/cart_items/:id` - Update item in cart.
- `DELETE /api/cart_items/:id` - Remove item from cart.
