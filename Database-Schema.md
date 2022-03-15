![isntagram-db-schema](https://user-images.githubusercontent.com/61633951/158400308-f18c10c5-1139-4954-b4ab-3fe6c65e596e.png)


## Users

| column name     | data type     | details                 |
|-----------------|---------------|-------------------------|
| id              | int           | not null, pk, increment |
| email           | string        | not null                |
| username        | string        | not null                |
| full_name       | string        | not null                |
| image_url       | string        | not null                |
| hashed_password | binary_string | not null                |
| created_at      | date          | not null                |
| updated_at      | date          | not null                |


## Pictures

| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | int       | not null, pk, increment |
| user_id     | int       | not null, foreign key   |
| url         | string    | not null                |
| caption     | string    | not null                |
| created_at  | date      | not null                |
| updated_at  | date      | not null                |


## Comments

| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | int       | not null, pk, increment |
| picture_id  | int       | not null, foreign key   |
| user_id     | int       | not null, foreign key   |
| content     | string    | not_null                |
| created_at  | date      | not_null                |
| updated_at  | date      | not_null                |