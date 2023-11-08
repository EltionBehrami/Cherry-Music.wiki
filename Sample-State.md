```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "eltion1",
        email: "eltion@email.com"
      },
      2: {
        id: 2,
        username: "eltion2",
        email: "eltion2@email.com"
      }
    },
    songs: {
      1: {
        id: 1,
        title: "song",
        artistId: 23,
        albumId: 10
      },
      2: {
        id: 2,
        title: "mySong",
        artistId: 4,
        albumId: 32
      },
      3: {
        id: 3,
        title: "ourSong",
        artistId: 11,
        albumId: 12
      }
    },
    albums: {
      1: {
        id: 1,
        title: "myAlbum",
        artistId: 10,
        songs: []
      },
      2: {
        id: 2,
        title: "myAlbum",
        artistId: 21,
        songs: []
      }
    },
    playlists: {
      1: {
        id: 1,
        userId: 13,
        title: "my playlist",
        description: "...text",
        songs: []
      },
      2: {
        id: 2,
        userId: 1,
        title: "playlist",
        description: "... more text",
        songs: []
      }
    },
    likes: {
      1: {
        id: 1,
        userId: 2,
        songId: 3
      },
      2: {
        id: 2,
        userId: 1,
        songId: 2
      }
    },
    artists: {
      1: {
        id: 1,
        name: "Eltion",
        bio: "description"
      }
    },
    playlist_songs: {
      1: {
        id: 1,
        songs: []
      }
    }
  }
}
```