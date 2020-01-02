## `users`
| column name      | data type   | details                       | 
| -----------      | ----------- | -----------                   |  
| `id`             | integer     | not null, unique, primary key |
| `username`       | string      | not null, unique, indexed     |
| `email`          | string      | not null, unique, indexed     |
| `password_digest`| string      | not null                      |
| `session_token`  | string      | not null, unique, indexed     |
| `created_at`     | date        | not null                      |
| `updated_at`     | date        | not null                      |

## `tracks`
| column name      | data type   | details                         | 
| -----------      | ----------- | -----------                     |  
| `id`             | integer     | not null, unique, primary key   |
| `track_name`     | string      | not null, indexed               |
| `artist_id`      | integer     | not null, indexed, foreign key  |
| `created_at`     | date        | not null                        |
| `updated_at`     | date        | not null                        | 

## `likes`
| column name      | data type   | details                         | 
| -----------      | ----------- | -----------                     |  
| `id`             | integer     | not null, unique, primary key   |
| `user_id`        | integer     | not null, indexed, foreign key  |
| `track_id`       | integer     | not null, indexed, foreign key  |
| `created_at`     | date        | not null                        |
| `updated_at`     | date        | not null                        | 