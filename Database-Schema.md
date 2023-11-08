### Users Table

| Column Name    | Type     | Description                            |
|:--------------:|:--------:|----------------------------------------|
| id             | bigint   | not null, unique                       |
| email          | string   | not null, unique                       |
| first_name     | string   | not null                               |
| last_name      | string   | not null                               |
| birthday       | date     | not null                               |
| password_digest| string   | not null                               |
| session_token  | string   | not null                               |

### Songs Table

| Column Name    | Type     | Description                            |
|:--------------:|:--------:|----------------------------------------|
| id             | bigint   | not null                               |
| title          | string   | not null                               |
| artist_id      | bigint   | not null                               |
| album_id       | bigint   |                                        |
| playlist_id    | bigint   |                                        |

belongs to: album 
belongs to: artist 
belongs to: playlist 

### Albums Table

| Column Name    | Type     | Description                            |
|:--------------:|:--------:|----------------------------------------|
| id             | bigint   | not null                               |
| title          | string   | not null                               |
| artist_id      | bigint   | not null                               |

belongs to: artist 
has many: songs 

### Playlists Table

| Column Name    | Type     | Description                            |
|:--------------:|:--------:|----------------------------------------|
| id             | bigint   | not null                               |
| user_id        | bigint   | not null                               |
| title          | string   | not null                               |
| description    | text     |                                        |

belongs to: user 
has many: songs 

### Likes Table

| Column Name    | Type     | Description                            |
|:--------------:|:--------:|----------------------------------------|
| id             | bigint   | not null                               |
| user_id        | bigint   | not null                               |
| song_id        | bigint   | not null                               |

belongs to: user 
belongs to: song 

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
