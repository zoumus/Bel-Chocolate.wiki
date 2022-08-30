```javascript
{
 entities: {
       users: {
             1: {
                  id: 1,
                  first_name: "Demo",
                  last_name: "User",
                  email: 'example1'
                }
              },
  cartItems: {
             1: {
                  id: 1,
                  userId: 1,
                  productId: 1,
                  price: 15,
                  quantity: 1
                }
              },
       products: {
             1: {
                  id: 1,
                  name: 'example2',
                  price: 15,
                  category: 'example3',
                  description: 'example4',
                  product_details: 'example5'
                }
              },
     reviews: {
             1: {
                  id: 1,
                  title: 'example4',
                  body: 'example5',
                  rating: 5,
                  userId: 1,
                  productId: 1
                }
             }
   categories: {
             1: {
                  id: 1,
                  name: 'example6',
                  productId: 1
                }
             }
          },
 session: {
            currentUser: 1
          },
  errors: {
            login: ['Invalid email or password'],
            reviewForm: ['Review cannot be blank']
          }
}
```