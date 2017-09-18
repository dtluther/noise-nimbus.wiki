`users`
-------

| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null, indexed |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| first_name | string | |
| created_at | datetime | not null |
| updated_at | datetime | not null |

`tracks`
--------
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| title | string | not null, indexed |
| genre | string | not null |
| user_id | integer | not null, indexed |
| id | integer | not null, primary key |
* `user_id` references `users`

`comments`
----------
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| body | text | not null |
| author_id | integer | not null, indexed |
| track_id | integer | not null, indexed |
| id | integer | not null, primary key |
* `author_id` references `users`
* `track_id` references `tracks`
