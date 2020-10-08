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
          picUrl: "orange_carrot.png",
          authorId: 1,
          wallId: 2
        }
      },
      users: {
        1: {
          id: 1,
          username: "Marc Thunderborg",
          imgUrl: "happy_robot.png",
          coverPhotoUrl: "lovely_yosemite.png",
          bio: "I love coding",
          birthday: "5/14/1984",
          location: "Menlo Park, CA",
          work: "CEO"        
        },
        2: {
          id: 2,
          username: "Jimothy G. Buckets",
          imgUrl: "2020_champs.png",
          coverPhotoUrl: "larry_o_b.png"
          bio: "I love basketball",
          birthday: "9/14/1989",
          location: "Miami, FL",
          work: "NBA Player"   
        },
        3: {
            id: 3,
            username: "Java Script"
            imgUrl: "good_coffee.png",
            coverPhotoUrl: "neo.png",
            bio: "Ooowee",
            birthday: "12/4/1995",
            location: "Pittsburgh, PA",
            work: "Lots of stuff"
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
      loading: true/false,
      modal: true/false
    },
    errors: {
      login: ["Incorrect email/password combination"],
      postForm: ["Post body cannot be blank"],
    },
    session: { currentUserId: 2 }
  }