HTML
* `GET / StaticPagesController#root`

API Endpoints

`users`
* `GET /api/users/:user_id` - returns the information of specified user
* `POST /api/users` - sign up

`restaurants`
* `GET /api/restaurants` - returns the information of restaurants, including their menu items, prices, and location. 
* `POST /api/restaurants` - sign up
* `GET /api/restaurants/:restaurant_id` - returns the information of a specified restaurant

`session-users`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`session-restaurants`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`orders`
* `GET /api/orders` - returns relevant orders (filtered by data/params)
* `POST /api/orders` - creates an order
* `DELETE /api/orders/:id` - remove an order

For seeding database/bonus:

`items`
* `POST /api/items` - create an item
* `PATCH /api/items/:id` - edit an item
* `DELETE /api/items/:id` - delete an item