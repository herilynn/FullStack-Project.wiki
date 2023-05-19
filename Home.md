# MVP list:
## 1. Hosting on Render
## 2. User Authentication
## 3. Production README

  + 4 others from the MVP list (total of 7)
(not sure where the list is as the MVP list seems to only have the 3 required ones only)

## 4. being able to use google maps to find events nearby 
+ (assuming this would require an API; didn't work with API for JS project so may give myself 3 days or more to familiarize with APIs)
## 5. being able to search for a group/meetup/event; 
+ after completing google maps being able to pinpoint a location; the user should be able to extract events in that location based on what the user inputs (2-3 days)
## 6. being able to join a group/meetup/event; when the user clicks on an event of interest; 
+ the user should have an option to join said event. When clicked; the user should be added to the event rsvp. (2-3 days)
## 7. being able to create a group/meetup/event; 
+ user should be able to have an option to create their own individual events by clicking a "Create event" button. When the event is created; the site should also have their event listed on the site as well. (2-3 days)

Schema
users
|   column name    |data type|  details                   |
|------------------|---------|----------------------------|
|    id            |  bigint |not null                    |
| username         |  string |not null, indexed, unique   |
|  email           | string  |not null, indexed, unique   |
| password_digest  | string  |not null                    |
| session_token    | string  |not null, indexed, unique   |
| created_at       |date-time|not null                    |
| updated_at       |date-time|not null                    |

index on username, unique: true
index on email, unique: true
index on session_token, unique: true
has_many own_events
has_many events

events
|   column name    |data type|  details                   |
|------------------|---------|----------------------------|
|    id            |  bigint |not null                    |
| event_name       |  string |not null, indexed, unique   |
|event_details     | string  |not null                    |
| creator_id       | integer |not null, indexed, foreign key|
| created_at       |date-time|not null                    |
| updated_at       |date-time|not null                    |

creator_id references users
index on creator_id
belongs_to creator

rsvp
|   column name    |data type|  details                   |
|------------------|---------|----------------------------|
|    id            |  bigint |not null                    |
| user_id          |  bigint |not null, indexed, foreign key|
|event_id          |  bigint |not null, indexed, foreign key|
| created_at       |date-time|not null                    |
| updated_at       |date-time|not null                    |

user_id references users
event_id references events
index on [:event_id, :user_id], unique: true
belongs_to events
belongs_to users