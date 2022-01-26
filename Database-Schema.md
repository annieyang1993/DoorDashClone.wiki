**`users`**

|  column name    | data type | details                   |
|-----------------|-----------|---------------------------|
|`id`             | integer   | not null, primary key     |
|`username`       | string    | not null, indexed, unique |
|`email`          | string    | not null, indexed, unique |
|`password_digest`| string    | not null                  |
|`session_token`  | string    | not null, indexed, unique |
|`created_at`     | datetime  | not null                  |
|`updated_at`     | datetime  | not null                  |
|`location`       | string    |                           |

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true

**`restaurants`**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
|`id`             | integer   | not null, primary key     |
|`name`           | string    | not null                  |
|`email`          | string    | not null, indexed, unique |
|`phone`          | string    |                           |
|`location`       | string    | not null                  |
|`password_digest`| string    | not null                  |
|`session_token`  | string    | not null, indexed, unique |
|`created_at`     | datetime  | not null                  |
|`updated_at`     | datetime  | not null                  |

* index on `email`, unique: true
* index on `session_token`, unique: true

**`items`**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
|`id`             | integer   | not null, primary key     |
|`name`           | string    | not null                  |
|`quantity`       | integer   | not null                  |
|`restaurant_id`  | integer   | not null                  |
|`price`          | float.    | not null                  |

* `restaurant_id` references `restaurants`

**`orders`**

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
|`id`             | integer   | not null, primary key     |
|`restaurant_id`  | string    | not null                  |
|`item_id`        | integer   | not null                  |
|`quantity`       | integer   | not null                  |
|`user_id`        | integer   | not null                  |
|`created_at`     | datetime  | not null                  |
|`checked_out?`   | boolean   | not null                  |
|`filled?`        | boolean   | not null                  |

* `restaurant_id` references `restaurants`
* `item_id` references menu `items`