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

## Photos
| Column name   |  Data type   |  details |
| ------------- |:------------:|:--------:|
| id            | integer      | not null, primary key|
| description   | string       | not null|
| title         | string       | not null|
| photographer_id| integer     | not null, index, foreign key|
| created_at   | datetime      | not null|
| updated_at   | datetime      | not null|
* photographer_id references Users
* index on photographer_id

## Likes
| Column name   |  Data type   |  details |
| ------------- |:------------:|:--------:|
| id            | integer      | not null, primary key|
| user_id       | integer      | not null, index, foreign key|
| photo_id      | integer      | not null, index, foreign key|
| created_at   | datetime      | not null|
| updated_at   | datetime      | not null|
* user_id references Users
* photo_id references Photos
* index on [:photo_id, :user_id], unique: true
* index on :user_id, unique: true

## Comments
| Column name   |  Data type   |  details |
| ------------- |:------------:|:--------:|
| id            | integer      | not null, primary key|
| user_id       | integer      | not null, index, foreign key|
| photo_id      | integer      | not null, index, foreign key|
| body          | string       | not null|
| created_at   | datetime      | not null|
| updated_at   | datetime      | not null|
* user_id references Users
* photo_id references Photos
* index on [:photo_id, :user_id], unique: true
* index on :user_id, unique: true
