# Routes


## API Endpoints

### `users`
* `GET /api/users` - returns the user information for a given Server
* `POST /api/users` - sign up

### `messages`
* `GET /api/messages` - returns the next 20 messages of a given room
* `POST /api/messages` - creates a message within a given room

### `frienships`
* `POST /api/friendships` - add a new friend
* `DELETE /api/friendships` - delete a friend

### `server memberships`
* `POST /api/server_memberships` - join a server
* `DELETE /api/server_memberships` - leave a server

### `servers`
* `POST /api/servers` - create a new server
* `DELETE /api/servers` - delete an owned server

### `rooms`
* `POST /api/rooms` - create a new room
* `DELETE /api/rooms` - delete an owned room
