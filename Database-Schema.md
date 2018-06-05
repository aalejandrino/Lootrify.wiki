## `users`

| Column Name  | Data Type      | Details       |
| :---         |     :---:      | :---          |
| `id`         | integer        | null false, primary key |
| `user_name`  | string         | null false, indexed |
| `email`      | string         | null false, indexed, unique |
| `phone`      | string         | unique     |
| `img_url`    | string         | null false |
| `password_digest` | string      | null false |
| `session_token` | string        | null false, indexed, unique |
| `created_at`	| datetime	| null false |
| `updated_at`	| datetime	| null false |

* index on `username, unique: true`
* index on `session_token, unique: true`

## `friends`

| Column Name  | Data Type      | Details    |
| :---         |     :---:      | :---       |
| `user_id`    | integer        | null false |
| `friend_id   | integer        | null false |
| `created_at` | datetime	| null false |
| `updated_at` | datetime	| null false |

* both `user_id` and `friend_id` reference users
* index on `user_id`


## `bills`

| Column Name  | Data Type      | Details       |
| :---         |     :---:      | :---          |
| `id`         | integer        | null false, primary key |
| `title`      | string         | null false |
| `creator_id` | integer        | null false, indexed, foreign key |
| `num_members`| integer        | null false |
| `total_bill` | integer        | null false |
| `split_price`| integer        | null false |
| `date`       | date           | null false |

## `bill memberships`

| Column Name  | Data Type      | Details       |
| :---         |     :---:      | :---          |

## comments

| Column Name  | Data Type      | Details       |
| :---         |     :---:      | :---          |
| id           | integer        | null false, primary key |
| bill_id      | integer        | null false |
| author_id    | integer        | null false |
| body         | text           | null false |
