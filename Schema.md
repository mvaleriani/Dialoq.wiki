# Database Tables

## users
| column name      | data type     | details                        |
| -------------    |:-------------:| -----:                         |
|  id              |  integer      |                                |
|  username        |  string       |  null: false                   |
|  email           |  string       |  unique: true                  |
|  password_digest |  string       |  null: false                   |
|  session_token   |  string       |  null: false                   |
|  image_url       |  string       |  (assigned if null)            |
|  online_status   |  string       |  (limit to "online"/"offline") |


## friendships
| column name      | data type     | details      |
| -------------    |:-------------:| -----:       |
|  id              |  integer      |              |
|  user_id         |  integer      |  null: false |
|  friend_id       |  integer      |  null: false |


## user_blocks
| column name      | data type     | details      |
| -------------    |:-------------:| -----:       |
|  id              |  integer      |              |
|  user_id         |  integer      |  null: false |
|  blocked_user_id |  integer      |  null: false |


## servers
| column name      | data type     | details                   |
| -------------    |:-------------:| -----:                    |
|  id              |  integer      |                           |
|  name            |  string       | null: false, unique: true |
|  admin_id        |  integer      | null: false               |
|  icon_url        |  string       | (assigned if null)        |
|  dm status       |  boolean      | null: false               |


## server_memberships
| column name      | data type     | details     |
| -------------    |:-------------:| -----:      |
|  id              |  integer      |             |
|  user_id         |  integer      | null: false |
|  server_id       |  integer      | null: false |
|  order_index     |  integer      | null: false |


## chategories
| column name      | data type     | details      |
| -------------    |:-------------:| -----:       |
|  id              |  integer      |              |
|  name            |  string       |  null: false |
|  server_id       |  integer      |  null: false |


## rooms
| column name      | data type     | details       |
| -------------    |:-------------:| -----:        |
|  id              |  integer      |               |
|  name            |  string       |  null: false  |
|  chategory_id    |  integer      |               |
|  pinned_id       |  integer      |  (message_id) |
|  server_id       |  integer      |  null: false  |


## dm_room_memberships
| column name      | data type     | details      |
| -------------    |:-------------:| -----:       |
|  id              |  integer      |              |
|  user_id         |  integer      |  null: false |
|  room_id         |  integer      |  null: false |


## messages
| column name      | data type     | details      |
| -------------    |:-------------:| -----:       |
|  id              |  integer      |              |
|  body            |  text         |  null: false |
|  user_id         |  integer      |  null: false |
|  room_id         |  integer      |  null: false |
|  timestamp       |  string       |  null: false |

