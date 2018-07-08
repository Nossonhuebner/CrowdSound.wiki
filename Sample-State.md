````
{
  entities: {
    albums: {
      1: {
        id: 1,
        title: "Blue skies",
        imageUrl: "www.imgur.com/1242f3",
        artistId: 11,
      },
      2: {
        id: 2,
        title: "Over the hill",
        imageUrl: "www.imgur.com/gr84bf3",
        author_id: 25
      }
    },
    tracks: {
      1: {
         title: "Chandalier",
         trackUrl: "www.soundcloud.com/sq2qaabgwe4",
         artistId: 23,
         albumId: 63,
         likers: [34, 134, 235, 246, 246, 2453],
         reposters: [23, 114, 212, 226, 2146, 2525]
      },
      2: {
         title: "Too long",
         trackUrl: "www.soundcloud.com/s5g2safe3g4",
         artistId: 23,
         albumId: 42,
         likers: [234, 246, 5638, 3246575, 357645327],
         reposters: [2, 12, 122, 241, 1446, 2405]
      }
    },
    users: {
      11: {
         username: "robster90",
         profilePic: "www.imgur.com/sdf3g4",
         bannerId: "www.imgur.com/sew13424",
         following: [1, 2, 6, 13, 24, 63, 39],
         followers: [234, 643, 2411, 9238]
      },
      25: {
         username: "jameswacht",
         profilePic: "www.imgur.com/sg3f3g9",
         bannerId: "www.imgur.com/we13v24",
         following: [43, 23, 346, 13613, 24365],
         followers: [234, 3256]
      }
    },
    comments: {
      1: {
         body: "awesome song!",
         userId: 23,
         trackId: 17
      },
      2: {
         body: "+++1",
         userId: 25,
         trackId: 12
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: {login: ["Incorrect username/password combination"]},
    session: {["Comment body cannot be blank"]}
  },
  session: { currentUserId: 25 }
}

````