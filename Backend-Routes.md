# Backend Routes

***

## HTML
- `GET /` - Home Page
## API Endpoints
 ### `session`
 - `POST /api/session` - login
 - `GET /api/session` - Get current user if someone is logged in
 - `DELETE /api/session` - logout
### `users`
  - `POST /api/users` - sign up
  - `GET /api/users/user_id` - get user's information
  - `PATCH /api/users/user_id` - update user's information
### `groups`
 - `POST /api/groups` - new group
 - `GET /api/groups/group_id` - specific group info
 - `PATCH /api/groups/group_id` - update group's information (ONLY if you're the creator)
