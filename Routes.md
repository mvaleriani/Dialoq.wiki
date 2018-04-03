## Frontend Routes
* `/` - splash page
* `/login` - login form
* `/signup`- sign up form
* `/@me` - shows the current user's friends and their online status
* `/@me/:room_id` - shows the current user's friends
* `/:server_id` - redirects to the first room within the server
* `/:server_id/:room_id` - shows a specific chatroom within a server

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `server memberships`
* `GET /api/server_memberships` - gets the current users servers
* `POST /api/server_memberships` - join a server
* `DELETE /api/server_memberships/:id` - leave a server

### `servers`
* `POST /api/servers` - create a new server
* `DELETE /api/servers/:id` - delete an owned server
* `GET /api/servers/:id/users` - get all members of a server (given that the current user is also a member of that server)

### `rooms`
* `POST /api/servers/:server_id/rooms` - create a new room
* `DELETE /api/servers/:server_id/rooms/:id` - delete an owned room

### `messages`
* `GET /api/servers/:server_id/rooms/:room_id/messages` - returns the next 20 messages of a given room (given that the current user is also a member of that server)
* `POST /api/servers/:server_id/rooms/:room_id/messages` - creates a message within a given room (given that the current user is also a member of that server)

### `friendships`
* `GET /api/friendships` - gets the current users' friends
* `POST /api/friendships` - adds a new friendship
* `DELETE /api/friendships/:friend_id` - deletes a friendship

### `dm_room_memberships`
* `GET /api/dm_room_memberships` - gets the current user's direct messaging rooms
* `POST /api/dm_room_memberships` - creates a new dm_room_membership
* `DELETE /api/dm_room_membership/:id` - deletes a dm_room_membership
