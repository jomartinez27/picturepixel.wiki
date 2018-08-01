## Users
| Column name   |  Data type   |  details |
| ------------- |:------------:|:--------:|
| id            | integer      | not null, primary-key|
| username      | string       | not null, unique|
| email         | string       | not null, unique|
| password_digest| string      | not null|