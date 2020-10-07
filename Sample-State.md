```js
{
    entities: {
      posts: {
        1: {
          id: 1,
          body: "Can't wait till Friday!",
          authorId: 1,
          wallId: 1
        },
        2: {
          id: 2,
          body: "Carrots for power",
          authorId: 1,
          wallId: 2
        }
      },
      users: {
        1: {
          id: 1,
          username: "Marc Thunderborg"       
        },
        2: {
          id: 2,
          username: "Jimothy G. Buckets",
          imgUrl: "2020_champs.png"
        },
        3: {
            id: 3,
            username: "Java Script"
        }
      },
      friend_requests: {
          1: {
              id: 1,
              requesterId: 1,
              requestedId: 3
          }
      },
      friendships: {
          1: {
              id: 1,
              friendA: 1,
              friendB: 2
          }
      },
      comments: {
          1: {
              id: 1,
              authorId: 2,
              body: "I prefer apricots",
              postId: 2
          }
      },
      likes: {
          1: {
              id: 1,
              likeableId: 1,
              likeableType: "post",
              userId: 2
          }
      }
    },
    ui: {
      loading: true/false
    },
    errors: {
      login: ["Incorrect email/password combination"],
      postForm: ["Post body cannot be blank"],
    },
    session: { currentUserId: 2 }
  }