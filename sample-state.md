# Sample State

``` js
{
  entities: {
    users: {
    1: {
        id: 1,
        username: "hero1974"
        imgUrl: "https://cdn.pixabay.com/photo/2018/07/11/15/14/the-man-1673444_560_621.jpg",
        followedIds: [2]
        },
    2: {
        id: 2,
        username: "shera1111"
        imgUrl: "https://cdn.pixabay.com/photo/2016/10/01/16/43/the-woman-967334_960_720.jpg",
        followedIds: [1]
      },
    3: {
        id: 3,
        username: "bobby1974"
        imgUrl: "https://cdn.pixabay.com/photo/2013/11/01/12/43/the-horse-367534_540_821.jpg",
        followedIds: [1, 2]
      }
    },
    pins: {
      1: {
        id: 1,
        imgUrl: "https://cdn.pixabay.com/photo/2016/10/11/26/23/birds-923334_934_450.jpg",
        userID: 1,
        boardID: 1
      },
      2: {
        id: 2,
        imgUrl: "https://cdn.pixabay.com/photo/2009/08/15/21/21/seashell-945334_745_151.jpg",
        userID: 2,
        boardID: 1
      },
      3: {
        id: 3,
        imgUrl: "https://cdn.pixabay.com/photo/2018/10/01/01/13/necklace-433334_634_670.jpg",
        userID: 2,
        boardID: 2
      }
    },
    board: {
      1: {
        id: 1,
        userID: 1
      },
      2: {
        id: 2,
        userID: 2
      },
      3: {
        id: 3,
        userID: 2
      }
    },
    connections: {
      1: {
        id: 1,
        follower_id: 1,
        followed_id: 2
      },
      2: {
        id: 2,
        follower_id: 1,
        followed_id: 1
      },
      3: {
        id: 3,
        follower_id: 3,
        followed_id: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    searchInput: ["No results found"],
  },
  session: { currentUserId: 2 }
}
```