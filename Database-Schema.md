## Users
| Column name   |  Data type   |  details |
| ------------- |:------------:|:--------:|
| id            | integer      | not null, primary-key|
| username      | string       | not null, unique|
| email         | string       | not null, unique|
| password_digest| string      | not null|
| session_token| string        | not null|
| created_at   | datetime      | not null|
| updated_at   | datetime      | not null|

* index at username, unique: true
* index at session_token, unique: true