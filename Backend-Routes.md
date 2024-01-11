## Backend Routes

### HTML
- `GET /`: `StaticPagesController#frontendIndex`

### API Endpoints

#### Users
- `GET /api/users/:id`: Fetch specific user data, including their cart items.
- `POST /api/users`: Sign up a new user.

#### Session
- `GET /api/session`: Restore session.
- `POST /api/session`: Log in.
- `DELETE /api/session`: Log out.

#### Products
- `GET /api/products`: Fetch all products.
- `GET /api/products/:id`: Fetch single product details, including reviews.
- `POST /api/products`: _Bonus_ - Create new product (admin only).
- `PATCH /api/products/:id`: _Bonus_ - Update product (admin only).
- `DELETE /api/products/:id`: _Bonus_ - Delete product (admin only).

#### Reviews
- `POST /api/reviews`: Create new review.
- `PATCH /api/reviews/:id`: Edit a review.
- `DELETE /api/reviews/:id`: Delete a review.

#### Cart Items
- `POST /api/cart_items`: Add item to cart.
- `PATCH /api/cart_items/:id`: Update item in cart.
- `DELETE /api/cart_items/:id`: Remove item from cart.
