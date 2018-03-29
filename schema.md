# Database Schema

## users
| column name      | data type     | details |
| -------------    |:-------------:| -----:  |
|  id              |  integer      |         |
|  username        |  string       |         |
|  email           |  string       |         |
|  password_digest |  string       |         |
|  session_token   |  string       |         |
|  image_url       |  string       |         |
|  online_status   |  string       |         |


## friendships
| column name      | data type     | details |
| -------------    |:-------------:| -----:  |
|  id              |  integer      |         |
|  user_id         |  integer      |         |
|  friend_id       |  integer      |         |


## user_blocks
| column name      | data type     | details |
| -------------    |:-------------:| -----:  |
|  id              |  integer      |         |
|  user_id         |  integer      |         |
|  blocked_user_id |  integer      |         |


## servers
| column name      | data type     | details |
| -------------    |:-------------:| -----:  |
|  id              |  integer      |         |
|  name            |  string       |         |
|  admin_id        |  integer      |         |
|  icon_url        |  string       |         |
|  searchable      |  boolean      |         |
|  dm status       |  boolean      |         |

## server_memberships
| column name      | data type     | details |
| -------------    |:-------------:| -----:  |
|  id              |  integer      |         |
|  user_id         |  integer      |         |
|  server_id       |  integer      |         |


## chategories
| column name      | data type     | details |
| -------------    |:-------------:| -----:  |
|  id              |  integer      |         |
|  name            |  string       |         |
|  server_id       |  integer      |         |


## rooms
| column name      | data type     | details             |
| -------------    |:-------------:| -----:              |
|  id              |  integer      |                     |
|  name            |  string       |                     |
|  chategory_id    |  integer      | limit 1, allow null |
|  pinned_id       |  integer      |                     |
|  server_id       |  integer      |                     |


## dm_room_memberships
| column name      | data type     | details |
| -------------    |:-------------:| -----:  |
|  id              |  integer      |         |
|  user_id         |  integer      |         |
|  room_id         |  integer      |         |


## messages
| column name      | data type     | details |
| -------------    |:-------------:| -----:  |
|  id              |  integer      |         |
|  body            |  text         |         |
|  user_id         |  integer      |         |
|  room_id         |  integer      |         |
|  timestamp       |  string       |         |

