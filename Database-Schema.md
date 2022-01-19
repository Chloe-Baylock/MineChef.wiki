# `users`
| column name | data type | details |
|-------------|-----------|---------|
| id | int | primary key, not null |
| username | varchar | unique, not null |
| email | varchar | unique, not null |
| hashed_password | varchar | not null |
| description | text |  |


# `posts`
| column name | data type | details |
|-------------|-----------|---------|
| id | int | primary key, not null |
| author_id | int | not null |
| title | varchar | not null |
| content | text | not null |


# `votes`
| column name | data type | details |
|-------------|-----------|---------|
| id | int | primary key, not null |
| is_up | bool | not null |
| voter_id | id | not null |
| post_id | id | not null |


# `friends`
| column name | data type | details |
|-------------|-----------|---------|
| id | int | primary key, not null |
| friend_A_id | int | not null |
| friend_B_id | int |  |



![Database](https://github.com/Chloe-Baylock/MineChef/blob/main/resources/Database2.png?raw=true)