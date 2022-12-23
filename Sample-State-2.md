```
{
    entities: {
      users: {
        1: {
          id: 1,
          username: "puppy_power",       
        },
        2: {
          id: 2,
          username: "cat_queen",
        },
        3: {
          id: 3,
          username: "animal_kingdom",
        }
      },
      favorites: {
          1: {
             id: 1, 
             userId: 2,
             animalId: 1
          }
      }
    },
    ui: {
      loading: true/false,
      modal: true/false
    },
    errors: {
      login: ["Incorrect username or password"],
      favoriteForm: ["Favorite body cannot be blank"],
    },
    session: { currentUserId: id }
}