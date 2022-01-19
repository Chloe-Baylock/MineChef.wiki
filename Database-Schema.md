# `users`
| column name | data type | details |
|-------------|-----------|---------|
| id | int | primary key, not null |
| username | varchar | unique, not null |
| email | varchar | unique, not null |
| hashed_password | varchar | not null |
| description | text |  |
| pfp_url | text | |


# `posts`
| column name | data type | details |
|-------------|-----------|---------|
| id | int | primary key, not null |
| author_id | int | foreign key, not null |
| title | varchar | not null |
| content | text | not null |


# `votes`
| column name | data type | details |
|-------------|-----------|---------|
| id | int | primary key, not null |
| is_up | bool | not null |
| voter_id | id | foreign key, not null |
| post_id | id | foreign key, not null |


# `friends`
| column name | data type | details |
|-------------|-----------|---------|
| id | int | primary key, not null |
| friend_A_id | int | foreign key, not null |
| friend_B_id | int | foreign key, not null |
| is_pending | bool | not null |


![Database](https://github.com/Chloe-Baylock/MineChef/blob/main/resources/Database5.png?raw=true)