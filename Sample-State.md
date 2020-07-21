```javascript
{
  entities: {
    current_user: {
      id: 3,
      first_name: "Charlie",
      last_name: "Kelly"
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
        author_id: 2,
        post_id: 1,
        parent_comment_id: null 
      }
    },
    reacts: {
      1: {
        id: 1,
        emoji_type: "Wow",
        reactor_id: 3,
        reactable_type: "Comment",
        reactable_id: 1
      }
    },
    friends: [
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
    ]
  },
  ui: {
    sample: "state"
  },
  errors: {
    sample: "state"
  },
  session: {
    sample: "state"
  }
}
```