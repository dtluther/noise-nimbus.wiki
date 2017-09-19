`users`
-------

| column name | data type | details |
| --- | --- | --- |
| email | string | not null, indexed |
| id | integer | not null, primary key |
| username | string | not null, indexed |
| first_name | string | |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |


`tracks`
--------
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| title | string | not null, indexed |
| genre | string | not null |
| user_id | integer | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `user_id` references `users`

`comments`
----------
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| body | text | not null |
| author_id | integer | not null, indexed |
| track_id | integer | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `author_id` references `users`
* `track_id` references `tracks`

`plays (joins table)`
--------
| column name | data type | details |
| --- | --- | --- |
| listener_id | integer | not null, indexed |
| track_id | integer | not null, indexed |
| date | date | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
