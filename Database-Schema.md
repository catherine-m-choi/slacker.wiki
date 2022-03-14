## Postgres Database Schema

### `users`
| **Column Name**     | **Data Type** | **Details**                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

_Need to work on defining the relationship with profiles: user has one profile per workspace. If they have multiple workspaces, they have multiple profiles, one for each workspace. Maybe:_
* `has_many profiles` and profiles would then have a validation scoped to user_id
* `has_and_belongs_to_many workspaces`

### `profiles`
| Column Name         | Data Type | Details                        |
|---------------------|-----------|--------------------------------|
| id                  | integer   | not null, primary key          |
| title               | string    |                                |
| phone               | string    |                                |
| skype               | string    |                                |
| real_name           | string    | not null                       |
| display_name        | string    | not null                       |
| status_text         | string    |                                |
| status_emoji        | string    |                                |
| status_expiration   | datetime  |                                |
| profile_picture_url | string    |                                |
| user_id             | integer   | not null, indexed, foreign key |
| workspace_id        | integer   | not null, indexed, foreign key |
| created_at          | datetime  | not null                       |
| updated_at          | datetime  | not null                       |

_Need to work on defining the relationship with user. Maybe:_
* `belongs_to user`
* `belongs_to workspace`
* `validates :user_id, uniqueness: { scope: :workspace_id }`
* `add_index :profiles, [:user_id, :workspace_id], unique: true` (Need to double check this works)

### `workspace`
| Column Name | Data Type | Details                        |
|-------------|:---------:|--------------------------------|
| `id`          |  integer  | not null, primary key          |
| `owner_id`    |  integer  | not null, indexed, foreign key |
| `name`        |   string  | not null, indexed              |
| `created_at`  |  datetime | not null                       |
| `updated_at`  |  datetime | not null                       |

* `owner_id` refers to user who owns workspace.
* `has_many channels`
* `has_and_belongs_to_many users`

### `conversations`
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    |                       |
| topic       | string    |                       |
| purpose     | string    |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `has_many users`
* `conversation has_many :messages, as: :messageable`

### `channels`
| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `workspace_id` | integer   | not null, indexed, foreign key |
| `name`         | string    | not null                       |
| `topic`        | string    |                                |
| `purpose`      | string    |                                |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* `belongs_to workspace`
* `has_many members`
* `has_many :messages, as: :messageable`

### `messages`
| Column Name      | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| user_id          | integer   | not null, indexed, foreign key |
| body             | text      | not null                       |
| messageable_id   | integer   | not null, indexed, foreign key |
| messageable_type | string    | not null, indexed              |
| created_at       | datetime  | not null                       |
| updated_at       | datetime  | not null                       |

* channels and conversations are messageable
* `has_many reactions`

### `user_workspace_join`
| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| user_id      | integer   | not null, indexed, foreign key |
| workspace_id | integer   | not null, indexed, foreign key |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |

### `reactions`
| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| reactions_id | integer   | not null, primary key |
| message_id   | integer   | not null, foreign key |
| user_id      | integer   | not null, foreign key |
| name         | string    | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

* `belongs_to message`
* `name` refers to name of the reaction, ie astonished, facepalm, etc