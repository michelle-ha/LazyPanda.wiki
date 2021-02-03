```js

{
  entities: {

    Posts: {
      1: {
        id: 1,
        body: "Pandas are the best animals. Share your thoughts!",
        authorId: 11,
      },
      2: {
        id: 2,
        body: "Post the funniest memes here",
        authorId: 27,
      }
    },

    Sections: {
      3: {
        id: 3,
        body: "Cutest ever! Check this out: https://abc7news.com/pandas-play-in-snow-giant-smithsonian-zoo-cute-animal-videos/10200262/",
        postId: 1,
        authorId: 27,
      },
      4: {
        id: 4,
        imgUrl: "https://static.thehoneycombers.com/wp-content/uploads/sites/4/2020/03/Best-funny-Coronavirus-memes-2020-Honeycombers-Bali-9.jpg",
        postId: 2,
        authorId: 11,
      }
    },

    Votes: {
      15: {
        id: 15
        postId: 1,
        userId: 11,
      },

    Comments: {
      5: {
        id: 5,
        body: "Awwww. Loved looking through this",
        postId: 1,
        authorId: 9,
      },
      6: {
        id: 6,
        Body: "Haha! Couldn't stop laughing!",
        sectionId: 4,
        authorId: 21,
      }
    },

    users: {
      11: {
        id: 1,
        email: "bob@gmail.com",       
      },
      27: {
        id: 27,
        email: "christine123@yahoo.com",
      }
      9: {
        id: 9,
        email: "fatCat@gmail.com",       
      },
      21: {
        id: 21,
        email: "UglyBetty@yahoo.com",       
      },
    },
  },

  ui: {
    loading: true/false,
    modal: true/false
  },

  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Post body cannot be blank"],
    sectionForm: ["Section body cannot be blank"],
    commentForm: ["Comment body cannot be blank"],
    votes: ["You cannot vote on the same post/section more than once"],
  },

  session: { currentUserId: 1 }
}

```