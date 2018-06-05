```JS
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "AdoboFrenzy",
        email: alejandrino.alfred@gmail.com,
        phone: (123) 456-7890,
        imgUrl: "http://default.jpg" (new users start with a default imgUrl or profile picture)
      },
      2: {
        id: 2,
        username: "DarkMagician",
        email: magicwins@yugioh.com,
        phone: (321) 654-0987,
        imgUrl: "https://yugiohmagician.jpg" (users can choose another profile picture to upload after sign up)
      },
      3: {
        id: 3,
        username: "MisterMoneyBags",
        email: uncle.sam@monopoly.com,
        phone: (777) 777-7777,
        imgUrl: "https://parkplace.jpg"
      }
    },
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
    },
    bills: {
      1: {
        title: "Breakfast the Cat's Birthday Bonanza",
        creator_id: 2,
        member_id: [1, 3, 5, 9],
        amount_owed: 500,
        split_type: "even"
      },
      2: {
        title: "Lake Tahoe Winter Trip",
        creator_id: 3,
        member_id: [5, 7, 10, 11],
        amount_owed: 800,
        split_type: "percentages"
      },
    },
    bill_memberships: {
      1: {
        member_id: 1,
        bill_id: 1
      },
      2: {
        member_id: 3,
        bill_id: 1
      },
      3: {
        member_id: 1,
        bill_id: 5
      },
    },
    comments: {
      1: {
        bill_id: 2,
        author_id: 1,
        body: "thank you for the $50. meow!"
      },
      2: {
        bill_id: 3,
        author_id: 5,
        body: "here is the $50 is owed you. woof!"
      }
    }
  },

  ui: {
    loading: true or false
  },
  errors: {
    login: ["Invalid username/password combination"],
    Bill: ["Amount cannot be negative"],
  },
  session: { currentUserId: 26}
}
```