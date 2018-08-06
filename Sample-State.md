```javascript
{
  entities: {
    photos: {
      1: {
        id: 1,
        description: 'at the beach',
        title: 'beach day',
        photographer_id: 1
      },
      2: {
        id: 2,
        description: 'lake tahoe during winter season',
        title: 'snow day',
        photographer_id: 2
      }
    },

    likes: {
      1: {
        id: 1,
        phot_id: 1,
        user_id: 2
      },
      2: {
        id: 2,
        photo_id: 2,
        user_id: 1
      }
    },

    users: {
      1: {
        id: 1,
        username: 'HEEYYY',
        email: 'hey@hey.io',
      },
      2: {
        id: 2,
        username: 'bob',
        email: 'bob@bob.io'
      }
    },

    comments: {
      1: {
        id: 1,
        user_id: 2,
        photo_id: 1,
        body: 'Cool beach weather!'
      },
      2: {
        id: 2,
        user_id: 1,
        photo_id: 2,
        body: 'Awesome snow'
      }
    },
    ui: {
      loading: true/false
    },
    errors: {
      login: ["Invalid username and/or password"],
      photos: ["Cannot upload empty photo"],
      signup: ["Username and/or password cannot be blank", "Password needs to be at least 6 characters"]
    },
    session: {
      currentUserId: 5
    }
  }
}
```