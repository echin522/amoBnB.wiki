# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `about`           | string    | not null                  |
| `location`        | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ index on `location`
+ `has_many listings`
+ `has_many reservations`
+ `has_many reviews`

  
## `listings`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `description`        | string    | not null                       |
| `offerings`          | string    | not null                       |
| `address`            | string    | not null                       |
| `lat`                | float     | not null                       |
| `lng`                | float     | not null                       |
| `max_guests`         | integer   | not null                       |
| `owner_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `owner_id` references `users`
+ index on `owner_id`
+ `belongs_to owner`

  
## `reservations`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `start_date`      | datetime  | not null                       |
| `end_date`        | datetime  | not null                       |
| `listing_id`      | integer   | not null, indexed, foreign key |
| `reserver_id`     | integer   | not null, indexed, foreign key |
| `number_of_guests`| integer   | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `reserver_id` references `users`  
+ `listing_id` references `listing`
+ index on `[:listing_id, :reserver_id], unique: true`
+ `belongs_to reserver`
+ `belongs_to listing`


## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `rating`          | integer   | not null                       |
| `body`            | string    | not null                       |
| `listing_id`      | integer   | not null, indexed, foreign key |
| `reviewer_id`     | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `reviewer_id` references `users`  
+ `listing_id` references `listing`
+ `belongs_to reviewer`
+ `belongs_to listing`