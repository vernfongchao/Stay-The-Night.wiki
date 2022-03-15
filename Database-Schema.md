![image](https://user-images.githubusercontent.com/91238232/158277517-f42ebaeb-ca68-4e26-bb5a-dd5022de0529.png)

![image](https://user-images.githubusercontent.com/91238232/158278264-4d58556c-60f1-4afa-9e8b-b8575ab3f455.png)

# Tables

## users
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key |
| first_name | integer | not null |
| last_name | integer | not null |
| email | string | not null, indexed, unique |
| username | string | not null, max_length: 40, indexed, unique |
| hashed_password | string | not null|
| created_at | datetime | not null |
| updated_at | datetime | not null |

- Index on `email, unique: true`
- Index on `username, unique: true`

## spots
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| user _id | integer | not null |
| address | string | not null |
| city | string | not null |
| state | string | not null |
| country | string | not null |
| name | string | not null |
| price | decimal | not null |
| description | string | not null |
| guest | integer | not null |
| bedrooms | integer | not null |
| bathrooms | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

- `user_id` references `users` Table

## reviews
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| user_id | integer | not null, foreign key  |
| spot_id | integer | not null, foreign key  |
| ratings | integer | not null |
| reviews | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

- `user_id` references `users` Table
- `spot_id` references `spots` Table

## images
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| image | string | not null |
| spot_id | integer | not null, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |

- `spot_id` references `spots` Table

## hosts

| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| user_id | integer | not null, foreign key|
| bio | string | not null |
| city | string | not null |
| state | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

- `user_id` references `users` Table

## spots
| column name | data type | details |
| ----------- | ----------- | -----------|
| id | integer | not null, primary key  |
| host _id | integer | not null |
| address | string | not null |
| city | string | not null |
| state | string | not null |
| country | string | not null |
| name | string | not null |
| price | decimal | not null |
| description | string | not null |
| guest | integer | not null |
| bedrooms | integer | not null |
| bathrooms | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

- `host_id` references `hosts` Table
