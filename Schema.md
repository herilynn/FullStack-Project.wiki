
Schema
users
|   column name    |data type|  details                   |
|------------------|---------|----------------------------|
|    `id`            |  bigint |not null, primary key       |
| `username`         |  string |not null, indexed, unique   |
|  `email`           | string  |not null, indexed, unique   |
| `password_digest`  | string  |not null                    |
| `session_token`    | string  |not null, indexed, unique   |
| `created_at`       |date-time|not null                    |
| `updated_at`       |date-time|not null                    |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many own_events`
+ `has_many events`

events
|   column name    |data type|  details                   |
|------------------|---------|----------------------------|
|    `id`           |  bigint |not null                    |
| `event_name`       |  string |not null, indexed, unique   |
|`event_details`     | string  |not null                    |
| `creator_id`       | integer |not null, indexed, foreign key|
| `created_at`       |date-time|not null                    |
| `updated_at`       |date-time|not null                    |

creator_id references users
index on creator_id
belongs_to creator

rsvp
|   column name    |data type|  details                   |
|------------------|---------|----------------------------|
|    `id`            |  bigint |not null                    |
| `user_id`          |  bigint |not null, indexed, foreign key|
|`event_id`          |  bigint |not null, indexed, foreign key|
| `created_at`       |date-time|not null                    |
| `updated_at`       |date-time|not null                    |

user_id references users
event_id references events
index on [:event_id, :user_id], unique: true
belongs_to events
belongs_to users