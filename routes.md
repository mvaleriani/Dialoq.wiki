# Routes
## Frontend Routes
* `/` - splash page
* `/login` - login form
* `/signup`- sign up form
* `/@me` - shows the current user's friends and their online status
* `/@me/:room_id` - shows the current user's friends
* `/:server_id` - redirects to the first room within the server
* `/:server_id/:room_id` - shows a specific chatroom with a server

## API Endpoints

### `users`
* `GET /api/users` - get all members of a server (given that the current user is also a member of that server)
* `POST /api/users` - sign up

### `server memberships`
* `GET /api/server_memberships` - gets the current users servers
* `POST /api/server_memberships` - join a server
* `DELETE /api/server_memberships` - leave a server

### `servers`
* `POST /api/servers` - create a new server
* `DELETE /api/servers` - delete an owned server

### `rooms`
* `POST /api/rooms` - create a new room
* `DELETE /api/rooms` - delete an owned room

### `messages`
* `GET /api/messages` - returns the next 20 messages of a given room (given that the current user is also a member of that server)
* `POST /api/messages` - creates a message within a given room (given that the current user is also a member of that server)

### `frienships`
* `POST /api/friendships` - adds a new friend 
* `DELETE /api/friendships` - deletes a friend

### `dm_room_memberships`
* `GET /api/dm_room_memberships` - gets the current user's direct messaging rooms
* `POST /api/dm_room_memberships` - adds a new dm_room_membership
* `DELETE /api/dm_room_membership/:id` - deletes a dm_room_membership
