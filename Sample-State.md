```js
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: 'Chris',
        lastName: 'Green',
        email: 'chris@green.com',
        // additional user fields
      },
      // ... other users
    },
    products: {
      2011: {
        id: 2011,
        name: 'Example Product',
        description: 'Description here',
        price: 199.99,
        category: 'Fitness',
        // additional product fields
      },
      // ... other products
    },
    reviews: {
      209: {
        id: 209,
        productId: 2011,
        userId: 1,
        rating: 5,
        comment: 'Fantastic product!',
        // additional review fields
      },
      // ... other reviews
    },
    categories: {
      'Fitness': {
        id: 'Fitness',
        name: 'Fitness',
        // additional category fields
      },
      // ... other categories for products
    },
    cartItems: {
      301: {
        id: 301,
        productId: 2011,
        userId: 1,
        quantity: 2,
        // additional cart item fields
      },
      // ... other items that are currently in the car
    }
  },
  session: {
    currentUserId: 1,
    // other session related info such as tokens, pw, etc
  },
  ui: {
    loading: false,
    modalOpen: false,
    // other UI state to be added
  },
  errors: {
    userErrors: [],
    productErrors: [],
    reviewErrors: [],
    // other error arrays to be added
  }
}
```