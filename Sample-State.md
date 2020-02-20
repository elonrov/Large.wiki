

  {
    entities: {
      users: {
       1: {
         id: 1,
         name: "Andre the Giant",
         favedStories: [3, 4],
         authoredStories: [1, 2]
       },
       2: {
         id: 2,
         name: "Shaq",
         favedStories: [5, 6],
         authoredStories: []
       },
      stories: {
       1: {
         id: 1,
         author: 2,
         title: "The Moon",
         body: "The moon is big",
         category: "Celestial Bodies"
       },
       2: {
         id: 2,
         author: 9,
         title: "Elephants",
         body: "Smaller than dinosaurs, but still pretty big.",
         category: "Beasts and other Fauna"
       },
       3: {
         id: 1,
         author: 9,
         title: "Trains, Planes, and Monster Trucks",
         body: "Smaller than dinosaurs, but still pretty big.",
         category: "Beasts and other Fauna"
       },
    }
    responses: {
      1: {
         id: 4,
         authorId: 5,
         storyId: 1,
         body: "It's not that big."
      },
    }
    faves: {
      id: 4,
      storyId: 2,
      userId: 6
    }
  },
  session: {
    currentUserId: 2
  },
  errors: {
    session: []; 
    stories: []; 
  }
}