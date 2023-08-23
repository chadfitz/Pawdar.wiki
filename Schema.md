## `users`

| **`column name`** | **`data type`** | **`details`**               |
|-------------------|-----------------|-----------------------------|
| id                | bigint          | not null, primary key       |
| username          | string          | not null, indexed, unique   |
| email             | string          | not null, indexed, unique   |
| password_digest   | string          | not null                    |
| session_token     | string          | not null, indexed, unique   |
| created_at        | datetime        | not null                    |
| updated_at        | datetime        | not null                    |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- has_many favorite_animals

## `animals`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | bigint        | not null, primary key          |
| type            | string        | not null                       |
| breed           | string        |                                |
| size            | string        | not null                       |
| gender          | string        | not null                       |
| age             | integer       | not null                       |
| color           | string        | not null                       |
| coat            | string        | not null                       |
| status          | string        | not null                       |
| name            | string        | not null                       |
| description     | string        |                                |
| environment     | string        |                                |
| organization_id | bigint        | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

- index on `organization_id, unique: true`
- belongs_to organization

## `organizations`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | bigint        | not null, primary key          |
| animal_id       | bigint        | not null, indexed, foreign key |
| location        | string        | not null                       |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

- index on `animal_id, unique: true`

## `favorites`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | bigint        | not null, primary key          |
| animal_id       | bigint        | not null, indexed, foreign key |
| user_id         | bigint        | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

- `user_id` references `users`
- `animal_id` references `animals`
- index on `[:animal_id, :organization_id], unique: true
- `belongs_to user`
- `belongs_to animal`

## `meet and greets`

| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| id              | bigint        | not null, primary key          |
| start_time      | string        | not null                       |
| date            | string        | not null                       |
| user_id         | bigint        | not null, indexed, foreign key |
| animal_id       | bigint        | not null, indexed, foreign key |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |

- `user_id` references `users`
- `animal_id` references `animals`
- index on `[:animal_id, :organization_id], unique: true
- `belongs_to user`
- `belongs_to animal`