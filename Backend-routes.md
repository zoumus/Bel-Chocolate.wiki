# HTML

* `GET /` - StaticPagesController#root

# API Endpoints

## **users**
* `GET /api/users` - returns user information of history orders
* `POST /api/users` - sign up
## **session**
* `GET/api/session/:id` - show
* `POST /api/session` - login
* `DELETE /api/session` - logout
## **cart_items**
* `GET /api/cart_items` - returns list of cart items
* `POST /api/cart_items` - adds a cart item
* `DELETE /api/cart_item/:id` - deletes a cart item
## **products**
* `GET /api/products` - returns all products 
* `GET /api/products/:id` - returns product and product's reviews
* `GET/api/categories/:categoryId/products` - all product by categoryId
## **reviews**
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edits a review
* `DELETE /api/reviews/:id` - removes a review

