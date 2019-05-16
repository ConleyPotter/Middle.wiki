    {
      entities: {
        users: {
          1: {
            id: 1,
            username: "Conley",
            authoredArticleIds: [1,2],
          },
          2: {
            id: 1,
            username: "Mashu",
            authoredArticleIds: [3,5],
            profilePictureImgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
          },
          3: {
            id: 1,
            username: "Soon-Mi",
            authoredArticleIds: [4],
          }
        },
        articles: {
          1: {
            id: 1,
            title: "The Middle is an Awesome Site",
            body: "This would be a really cool article...",
            authorId: 1,
          },
          2: {
            id: 2,
            title: "When Will We Know?",
            body: "I'm not even really sure...",
            authorId: 1,
          },
          3: {
            id: 3,
            title: "How Much Gluten Is In This Salad?",
            body: "I can't eat gluten so I have to know...",
            authorId: 2,
          },
          4: {
            id: 4,
            title: "What Music is the Best Music?",
            body: "In my personal opinion...",
            authorId: 3,
          },
          5: {
            id: 5,
            title: "What Programming Language Do You Use Most Often?",
            body: "I love to program  ...",
            authorId: 2,
          },
        },
        claps: {
          10: {
            likerId: 1
            articleId: 4
          }
          11: {
            likerId: 2
            articleId: 5
          }
          12: {
            likerId: 3
            articleId: 1
          }
        },
        comments: {
          1: {
            id: 1,
            authorId: 2,
            body: "this is a comment"
          },
          2: {
            id: 2,
            authorId: 1,
            body: "this is a comment"
          },
          3: {
            id: 3,
            authorId: 3,
            body: "this is a comment"
          },
        },
        follow: {
          1: {
            followerId: 1,
            followeeId: 2,
          },
          2: {
            followerId: 2,
            followeeId: 3,
          },
          3: {
            followerId: 3,
            followeeId: 1,
          },
        },
      },
      ui: {
        loading: true/false
      },
      errors: {
        login: ["Incorrect username/password combination"],
        articleForm: [
          "Article body cannot be blank",
          "Title cannot be blank"
        ],
        commentForm: [
          "Comment body cannot be blank"
        ]
      },
      session: { currentUserId: 1 }
    }