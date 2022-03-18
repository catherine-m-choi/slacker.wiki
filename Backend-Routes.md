## HTML
* `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns user's information
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `conversations`
* `GET /api/conversations` - returns all conversations
* `GET /api/conversations/:id` - returns conversation
* `POST /api/conversations` - creates conversation
* `PATCH /api/conversations/:id` - edits conversation
* `DELETE /api/conversations/:id` - removes conversation
* `GET /api/messages` - returns messages (filtered by `params`)

### `channels `
* `GET /api/channels` - returns all channels
* `GET /api/channels/:id` - returns channel
* `POST /api/channels` - creates channels
* `PATCH /api/channels/:id` - edits channels
* `DELETE /api/channels/:id` - removes channels
* `GET /api/messages` - returns messages (filtered by `params`)

### `messages`
* `POST /api/messages` - creates message
* `PATCH /api/messages/:id` - edits message
* `DELETE /api/messages/:id` - deletes message

### `reactions`
* `POST /api/reactions` - creates reaction
* `DELETE /api/reactions/:id` - removes reaction
