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

* has_one :library

### Library Table

| Column Name    | Type     | Description                            |
|:--------------:|:--------:|----------------------------------------|
| id             | bigint   | not null                               |
| user_id        | bigint   | not null                               |

* belongs_to :user 
* has_many :songs 
* has_many :artists through: :songs source: :artist 
* has_many :albums through: :songs source: :album
* has_many :playlists 

### Songs Table

| Column Name    | Type     | Description                            |
|:--------------:|:--------:|----------------------------------------|
| id             | bigint   | not null                               |
| title          | string   | not null                               |
| artist_id      | bigint   | not null                               |
| album_id       | bigint   |                                        |
| playlist_id    | bigint   |                                        |
| library_id     | bigint   |                                        |

* belongs to  :album 
* belongs to  :artist 
* belongs to  :playlist
* belongs to  :library


## Artists Table

| Column Name| Type  | Description |
|------------|-------|-------------|
| id         | string| not null    |
| name       | string| not null    |
| bio        | text  |             |

* has_many :songs 
* has_many :albums 


### Albums Table

| Column Name    | Type     | Description                            |
|:--------------:|:--------:|----------------------------------------|
| id             | bigint   | not null                               |
| title          | string   | not null                               |
| artist_id      | bigint   | not null                               |


* belongs to :artist 
* has many :songs 

### Playlists Table

| Column Name    | Type     | Description                            |
|:--------------:|:--------:|----------------------------------------|
| id             | bigint   | not null                               |
| user_id        | bigint   | not null                               |
| title          | string   | not null                               |
| description    | text     |                                        |
| library_id     | text     |                                        |

* belongs to :user 
* has many :songs 
* belongs_to :library 

### Playlist Songs Table

| Column Name    | Type     | Description                            |
|:--------------:|:--------:|----------------------------------------|
| id             | bigint   | not null                               |
| playlist_id    | bigint   | not null                               |
| song_id        | bigint   | not null                               |

* belongs_to :playlist
* belongs_to :song 

### Likes Table

| Column Name    | Type     | Description                            |
|:--------------:|:--------:|----------------------------------------|
| id             | bigint   | not null                               |
| user_id        | bigint   | not null                               |
| song_id        | bigint   | not null                               |

* belongs to  :user 
* belongs to  :song 


