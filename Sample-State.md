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
    tracks: {
      1: {
         title: "Chandalier",
         trackUrl: "www.soundcloud.com/sq2qaabgwe4",
         artistId: 23,
         albumId: 63,
         likes: 20042
      },
      2: {
         title: "Too long",
         trackUrl: "www.soundcloud.com/s5g2safe3g4",
         artistId: 23,
         albumId: 42,
         likes: 23421
      }
    },
    users: {
      11: {
         username: "robster90",
         profilePic: "www.imgur.com/sdf3g4",
         bannerId: "www.imgur.com/sew13424"
      },
      25: {
         username: "jameswacht",
         profilePic: "www.imgur.com/sg3f3g9",
         bannerId: "www.imgur.com/we13v24"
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