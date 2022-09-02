# HTML

* `GET /` - StaticPagesController#root

# API Endpoints

## **users**
* `GET /api/users` - returns user information of history orders
* `POST /api/users` - sign up
* `PATCH`
## **session**
* `GET/api/session/:id` - show
* `POST /api/session` - login
* `DELETE /api/session` - logout
## **cartItems**
* `GET /api/cartItems` - returns list of cart items
* `POST /api/cartItems` - adds a cart item
* `DELETE /api/cartItem/:id` - deletes a cart item
## **products**
* `GET /api/products` - returns all products
* `GET /api/products/:id` - returns product
## **reviews**
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edits a review
* `DELETE /api/reviews/:id` - removes a review

