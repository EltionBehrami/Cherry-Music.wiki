### Users Table

| Column Name    | Type     | Description                                       |
|:--------------:|:--------:|---------------------------------------------------|
| id             | bigint   | Unique identifier for each user (not null, unique)|
| username       | string   | User's chosen username (not null, unique)         |
| email          | string   | User's email address (not null, unique)           |
| password_digest| string   | Hashed and salted password (not null)             |
| session_token  | string   | User's session token (not null)                   |

### Songs Table

| Column Name    | Type     | Description                                |
|:--------------:|:--------:|--------------------------------------------|
| id             | bigint   | Unique identifier for each song (not null) |
| title          | string   | Title of the song (not null)               |
| artist_id      | bigint   | Artist's unique identifier (not null)     |
| album_id       | bigint   | Album's unique identifier                 |


### Albums Table

| Column Name    | Type     | Description                                  |
|:--------------:|:--------:|----------------------------------------------|
| id             | bigint   | Unique identifier for each album (not null) |
| title          | string   | Title of the album (not null)                |
| artist_id      | bigint   | Artist's unique identifier (not null)        |


### Playlists Table

| Column Name    | Type     | Description                                      |
|:--------------:|:--------:|--------------------------------------------------|
| id             | bigint   | Unique identifier for each playlist (not null)   |
| user_id        | bigint   | User who created the playlist (not null)         |
| title          | string   | Title of the playlist (not null)                 |
| description    | text     | A brief description of the playlist (not null)   |


### Likes Table

| Column Name    | Type     | Description                                |
|:--------------:|:--------:|------------------------------------------|
| id             | bigint   | Unique identifier for each like (not null) |
| user_id        | bigint   | User who liked the song (not null)        |
| song_id        | bigint   | Song that was liked (not null)            |

### Artist Profile Table

| Column Name    | Type     | Description                                |
|:--------------:|:--------:|--------------------------------------------|
| id             | bigint   | Unique identifier for each artist (not null) |
| name           | string   | Name of the artist (not null)               |
| bio            | string   | Artist's biography or description (not null) |

