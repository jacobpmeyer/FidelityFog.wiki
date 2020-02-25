# Sample State

        {
          entities: {
            users: {
              1: {
                id: 1,
                username: "flume",
                email: "flume@flume.com",
                gender: "Male",
                age: 28,
                bio: "Australian EDM producer/performer",
                tracksIds: [1, 2, 3]
              },
              2: {
                id: 2,
                username: "droeloe",
                email: "droeloe@droeloe.com",
                gender: "Male",
                age: 26,
                bio: "Dutch future bass duo featuring producer Vincent Rooijers and visual designer Hein Hamers.",
                trackIds: [4, 5, 6]
              },
              3: {
                id: 3,
                username: "charlixcx",
                email: "charli@xcx.com",
                gender: "Female",
                age: 28,
                bio: "English singer-songwriter",
                trackIds: [7, 8, 9]
              },
              4: {
                id: 4,
                username: "tokimonsta",
                email: "tokimonsta@tokimonsta.com",
                gender: "Female",
                age: 32,
                bio: "American record producer and DJ",
                trackIds: [10, 11, 12]
              }
            },
            tracks: {
              1: {
                id: 1,
                title: "Is It Cold in the Water?",
                artist_name: "flume",
                artist_id: 1,
                description: "A remix of the Sophie track of the same name that is as beautiful as it is haunting. Ft Eprom"
              },
              4: {
                id: 4,
                title: "JUMP",
                artist_name: "droeloe",
                artist_id: 2,
                description: "A bass heavy dance track you can't help but smile to"
              },
              7: {
                id: 7,
                title: "1999",
                artist_name: "charlixcx",
                artist_id: 3,
                description: "A fun pop track reminiscing about the innocence of childhood"
              },
              10: {
                id: 10,
                title: "Rose's Thorn",
                artist_name: "tokimonsta",
                artist_id: 4,
                descpition: "A chill track to study to"
              }
            },
            comments: {
              1: {
                id: 1
                body: "JUMP WITH ME" 
                track_id: 4
                user_id: 90
              }
              2: {
                id: 2
                body: "I'm not crying, you are!" 
                track_id: 1
                user_id: 91
              }
              3: {
                id: 3
                body: "A simpler time" 
                track_id: 7
                user_id: 92
              }
            }
          },
          ui: {
            loading: true/false
          },
          errors: {
            login: ["Incorrect username/password combination"],
            comment: ["Comment may not be empty"]
          },
          session: {
            currentUserId: 3
          }
        }