```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: h0meshake,
        email: mellow@gmail.com,
        trackIds: [2]
      }, 
      2: {
        id: 2,
        username: groovyq,
        email: schoolboy@tde.com,
        trackIds: [1]
      }
    },
    tracks: {
      1: {
        id: 1,
        trackname: 'collard greens',
        artistId: 2,
        albumId: 2,
      },
      2: {
        id: 2,
        trackname: 'not u',
        artistId: 1,
        albumId: 1
      },
    }
    albums: {
      1: {
        id: 1,
        albumName: 'fresh air',
        artistId: 1
      },
      2: {
        id: 2,
        albumName: 'oxymoron',
        artistId: 2
      }
    },
    likes: {
      1: {
        id: 1,
        userId: 1,
        trackId: 2
      },
      2: {
        id: 2,
        userId: 2,
        trackId: 1
      }
    },
    comments: {
      1: {
        id: 1,
        userId: 1,
        trackId: 2,
        body: 'sick bruh'
      },
      2: {
        id: 2,
        userId: 2,
        trackId: 1,
        body: 'tight'
      }
    }
    ui: {
      loading: true
    },
    session: {
      currentUserId: 1
    },
    errors: {
      login: ['Invalid login credentials'],
      trackUpload: ['Track name cannot be blank']
    }
  }
}
```