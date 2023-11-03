### Users Table

| Column Name    | Type     | Description                            |
|:--------------:|:--------:|----------------------------------------|
| id             | bigint   | not null, unique                       |
| username       | string   | not null, unique                       |
| email          | string   | not null, unique                       |
| password_digest| string   | not null                               |
| session_token  | string   | not null                               |

### Songs Table

| Column Name    | Type     | Description                            |
|:--------------:|:--------:|----------------------------------------|
| id             | bigint   | not null                               |
| title          | string   | not null                               |
| artist_id      | bigint   | not null                               |
| album_id       | bigint   |                                      |


### Albums Table

| Column Name    | Type     | Description                            |
|:--------------:|:--------:|----------------------------------------|
| id             | bigint   | not null                               |
| title          | string   | not null                               |
| artist_id      | bigint   | not null                               |


### Playlists Table

| Column Name    | Type     | Description                            |
|:--------------:|:--------:|----------------------------------------|
| id             | bigint   | not null                               |
| user_id        | bigint   | not null                               |
| title          | string   | not null                               |
| description    | text     |                                        |


### Likes Table

| Column Name    | Type     | Description                            |
|:--------------:|:--------:|----------------------------------------|
| id             | bigint   | not null                               |
| user_id        | bigint   | not null                               |
| song_id        | bigint   | not null                               |

### Artist Profile Table

| Column Name    | Type     | Description                            |
|:--------------:|:--------:|----------------------------------------|
| id             | bigint   | not null                               |
| name           | string   | not null                               |
| bio            | string   |                                        |

### Playlist Songs Table

| Column Name    | Type     | Description                            |
|:--------------:|:--------:|----------------------------------------|
| playlist_id    | bigint   | not null                               |
| song_id        | bigint   | not null                               |
