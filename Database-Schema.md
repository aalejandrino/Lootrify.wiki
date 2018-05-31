## users

| Column Name  | Data Type      | Details       |
| :---         |     :---:      | :---          |
| id           | integer        | null false, primary key |
| username     | string         | null false, indexed |
| email        | string         | null false, indexed, unique |
| phone        | string         | unique     |
| img_url      | string         | null false |
| friend_id    | integer        |            |
| password_digest | string      | null false |
| session_token | string        | null false, indexed, unique |
| created_at	| datetime	| null false |
| updated_at	| datetime	| null false |

* index on username, unique: true
* index on session_token, unique: true

## groups

| Column Name  | Data Type      | Details       |
| :---         |     :---:      | :---          |
| id           | integer        | null false, primary key |
| creator_id   | integer        | null false, indexed, foreign key |
| member_id    | integer        | null false |
| created_at   | datetime	| null false |
| updated_at   | datetime	| null false |

* creator_id & member_id references users
* index on creator_id

## bills

| Column Name  | Data Type      | Details       |
| :---         |     :---:      | :---          |
| id           | integer        | null false, primary key |
| title        | string         | null false |
| creator_id   | integer        | null false, indexed, foreign key |
| member_id    | integer        | null false |
| amount_owed  | integer        | null false |
| split_type   | string         |            |
| date         | date           | null false |
| payer_id     | integer        | null false |
| chart_id     | integer        | |

## comments

| Column Name  | Data Type      | Details       |
| :---         |     :---:      | :---          |
| id           | integer        | null false, primary key |
| bill_id      | integer        | null false |
| author_id    | integer        | null false |
| body         | text           | null false |
