    users: {
      1: {
        id: 1,
        username: "AdoboFrenzy",
        imgUrl: "http://default.jpg" (new users start with a default imgUrl or profile picture)
      },
      2: {
        id: 2,
        username: "DarkMagician",
        imgUrl: "https://default.jpg"
      },
      3: {
        id: 3,
        username: "MisterMoneyBags",
        imgUrl: "https://default.jpg"
      }
    }
 
    groups: {
      1: {
        id: 1,
        name: "Three Stooges",
        creator_id: 3,
        member_id: [1,2,3]
      },
      2: {
        id: 2,
        name: "The Avengers",
        creator_id: 1,
        member_id: [5,9,15,20,23]
     },
    }
    ui: {
      loading: true or false
    },
    errors: {
      login: ["Invalid username/password combination"],
      Bill: ["Amount cannot be negative"],
    }