# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users`
* `POST /api/users` - sign up
### `session`
* `POST /api/users` - log in
* `DELETE /api/session` - log out
### `shoes`
### `items`
### `cart_items`
* `POST /api/cart_items/:user_id/items` - add an item to card
* `DELETE /api/cart_items/:user_id/items`