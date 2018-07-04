````Routesdsfgdsfg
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
    artists: {
      1: {
         name: "Sia",
         profilePic: "www.imgur.com/s5g23g4"
      },
      2: {
         name: "Lil Punk",
         profilePic: "www.imgur.com/r23234b"
      }
    },
    tracks: {
      1: {
         title: "Chandalier",
         trackUrl: "www.soundcloud.com/sq2qaabgwe4",
         artistId: 23,
         albumId: 63
      },
      2: {
         title: "Too long",
         trackUrl: "www.soundcloud.com/s5g2safe3g4",
      }
    },
    users: {
      11: {
         username: "robster90",
         profilePic: "www.imgur.com/sdf3g4",
         artistId: 17,
         albumId: 11
      },
      25: {
         username: "jameswacht",
         profilePic: "www.imgur.com/sg3f3g9"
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
    login: ["Incorrect username/password combination"],
    comment: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 25 }
}

````