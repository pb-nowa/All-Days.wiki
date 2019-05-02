# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/:id` - returns user information and `cart_items`
* `POST /api/users` - sign up
### `session`
* `POST /api/users` - log in
* `DELETE /api/session` - log out
### `shoes`
* `GET /api/shoes` - returns shoes (filtered by `data`/`params`)
### `items`
* `GET /api/items/:gender` - returns items by gender (filtered by `shoes_id`) 
### `cart_items`
* `POST /api/cart_items/:user_id/items` - add an item to the cart
* `DELETE /api/cart_items/:user_id/items` - remove an item from the cart