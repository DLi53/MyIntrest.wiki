```
{
   entities: {
     users: {
       1: {
           id: 1,
           username: "demouser",
           email: "demouser@gmail.com",
           age: 30,
           pins: [1],
           boards: [1],
           followers: [1, 2],
           followings: [1, 2]
       },
       2: {
           id: 2,
           username: "daniel",
           email: "daniel@gmail.com",
           age: 28,
           pinsId: [2,3], 
           boardsId: [2],
       },
       3: {
           id: 3,
           username: "vivian",
           email: "vivian@gmail.com",
           age: 27,
           pinsId: [3], 
           boardsId: [],
       }
    },
     pins: {
       1: {
           id: 1,
           title: "CoCo",
           description: "goodDoggo", 
           userId: 1,
           boardId: 1, 
           url: ""
       },
       2: {
           id: 2,
           title: "LebronJames",
           description: "Goat", 
           userId: 2,
           boardId: 2, 
           url: ""
       },
       3: {
           id: 3,
           title: "NYC",
           description: "City that don't sleep", 
           userId: 3,
           boardId: 3, 
           url: ""
       }
     },
     boards: {
        1: {
           id: 1,
           name: "Travel",
           description: "Places I wanna go",
           public: true, 
           userId: 1,
           pinsId: [3]
        },
        2: {
           id: 2,
           name: "Memes",
           description: "Make me laugh",
           public: true, 
           userId: 3,
           pinsId: [3]
        },
        3: {
           id: 3,
           name: "Sports",
           description: "Bronto",
           public: true, 
           userId: 2,
           pinsId: [2]
        }
     },
     follows: {
        1: {
           id: 1,
           follower_id: 1,
           followee_id: 2
        },
        2: {
           id: 2
           follower_id: 2,
           followee_id: 1
        },
        3: {
           id: 3
           follower_id: 3,
           followee_id: 2
        },
        4: {
           id: 4
           follower_id: 2,
           followee_id: 3
        }
     }
   },
  ui: {
    loading: true/false,
    modalOpen: true/false
  },
  errors: {
    userErrors: ["Username or Password can't be blank"],
    sessionErrors: ["Invalid Username or Password Combination"],
    pinErrors: ["Title can't be blank"],
    boardErrors: ["Name can't be blank"]
  },
  session: { currentUserId: 1 }
  
}
```