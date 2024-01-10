```js
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: 'Chris',
        lastName: 'Green',
        email: 'chris@green.com',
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
        Brand: 'Runrun',
        dimensions: '4ft x 4ft',
        weight: '25 lbs',
      },
      // ... other products
    },
    reviews: {
      209: {
        id: 209,
        productId: 2011,
        userId: 1,
        rating: 5,
        title: 'Great',
        comment: 'Fantastic product!',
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
      },
      // ... other items that are currently in the cart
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