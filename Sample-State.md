```{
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
      animals: {
        1: {
            id: 1,
            organization_id: 3,
            type: dog,
            breed: "Akita",
            size: "Medium",
            gender: "Male",
            age: "Young",
            color: "White",
            coat: null,
            status: "adoptable",
            name: "Satchmo",
            description: null,
            environment: {
                "children": false,
                "dogs": true,
                "cats": true
            }
        },
        2: {
            id: 2,
            organization_id: 4,
            type: "Cat",
            breed: "American Shorthair",
            size: "Medium",
            gender: "Female",
            age: "Young",
            color: "Tortoiseshell",
            coat: "Short",
            status: "adoptable",
            name: "Nebula",
            description: "Nebula is a shorthaired, shy cat. She is very affectionate once she warms up to you.",
            environment: {
                "children": true,
                "dogs": true,
                "cats": true
            }
        }
      },
      organizations: {
        1: {
            id: 1,
            animal_ids: {
                animal_id: 3,
                animal_id: 20,
                animal_id: 52,
                animal_id: 66,
                animal_id: 137,
            },
            location: "San Francisco, CA"
        },
        2: {
            id: 2,
            animal_ids: {
                animal_id: 10,
                animal_id: 24,
                animal_id: 58,
                animal_id: 101,
                animal_id: 152,
            },
            location: "San Francisco, CA"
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