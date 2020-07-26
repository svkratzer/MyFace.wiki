```javascript
{
  entities: {
    users: {
      3: {
        id: 3,
        firstName: "Charlie",
        lastName: "Kelly"
      },
      1: {
        id: 1,
        first_name: "Frank",
        last_name: "Reynolds"
      },
      2: {
        id: 2,
        first_name: "Taddy",
        last_name: "Mason"
      }
    },
    posts: {
      1: {
        id: 1,
        body: "I eat stickers all the time, dude!",
        author_id: 3,
        wall_id: 3
      },
      2: {
        id: 2,
        body: "Can I offer you a nice egg in this trying time?",
        author_id: 1,
        wall_id: 3,
      }
    },
    comments: {
      1: {
        id: 1,
        body: "OOOOOOHWEEEEEEEEEE",
        authorId: 2,
        postId: 1,
        parentCommentId: null 
      }
    },
    friends: [
      1,
      2
    ]
  },
  errors: {
    session: []
  },
  session: {
    currentUserId: 3
  }
}
```