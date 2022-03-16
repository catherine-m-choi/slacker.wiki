## Postgres Database Schema

### `users`
| Column Name         | Data Type | Details                   |
|---------------------|-----------|---------------------------|
| `id`                  | integer   | not null, primary key     |
| `username`            | string    | not null, indexed, unique |
| `email`               | string    | not null, indexed, unique |
| `password_digest`     | string    | not null                  |
| `session_token`       | string    | not null, indexed, unique |
| `title`               | string    |                           |
| `phone`               | string    |                           |
| `skype`               | string    |                           |
| `display_name`        | string    |                           |
| `status_text`         | string    |                           |
| `status_emoji`        | string    |                           |
| `status_expiration`   | datetime  |                           |
| `profile_picture_url` | string    |                           |
| `created_at`          | datetime  | not null                  |
| `updated_at`          | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### `conversations`
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    |                       |
| `topic`       | string    |                       |
| `purpose`     | string    |                       |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* `has_many users`
* `conversation has_many :messages, as: :messageable`

### `channels`
| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `name`         | string    | not null                       |
| `topic`        | string    |                                |
| `purpose`      | string    |                                |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* `has_many members`
* `has_many :messages, as: :messageable`

### `messages`
| Column Name       | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `user_id`           | integer   | not null, indexed, foreign key |
| `body`              | text      | not null                       |
| `messageable_id`    | integer   | not null, indexed, foreign key |
| `messageable_type`  | string    | not null, indexed              |
| `parent_message_id` | integer   | indexed                        |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* channels and conversations are messageable
* index on `user_id`
* index on `messageable_id`
* index on `messageable_type`
* index on `parent_message_id`
* `has_many reactions`
* `has_many :child_messages, class_name: 'Message', foreign_key: :parent_message_id`
* `belongs_to :parent_message, class_name: 'Message', foreign_key: :parent_message_id, optional: true`

### `reactions`
| Column Name  | Data Type | Details               |
|--------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `message_id`   | integer   | not null, foreign key |
| `user_id`      | integer   | not null, foreign key |
| `name`         | string    | not null              |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |

* `belongs_to message`
* `name` refers to the name of the reaction, ie astonished, facepalm, etc