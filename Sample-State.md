```javascript
{
  entities: {
    notes: {
      1: {
        id: 1,
        title: "Fantastic Mr. Fox",
        body: {
          text: "The book is better than the movie.", 
          attributes: {
            bold: true
          }
        },
        notebook_id: 2,
        tag_ids: [1, 4]
      },
      2: {
        id: 2,
        title: "Lorem Ipsum <3",
        body: {
          text: "Lorem Ipsum", 
          attributes: {
            italic: true
          }
        },
        notebook_id: 1,
        tag_ids: [2, 3]
      }
    },
    notebooks: {
      1: {
        id: 1,
        title: "Stuff about Lorem Ipsum",
        note_ids: [2]
      },
      2: {
        id: 2,
        title: "Stuff about movies",
        note_ids: [1]
      }
    },
    users: {
      1: {
        id: 1,
        username: "mrs_fox",
        notebook_ids : [2]
      },
      2: {
        id: 2,
        username: "guest",
        notebook_ids : [1]
      }
    },
    tags: {
      1: {
        id: 1,
        name: "movie"
      },
      2: {
        id: 2,
        name: "filler"
      },
      3: {
        id: 3,
        name: "bobross"
      },
      4: {
        id: 4,
        name: "animated"
      },
    }
  },
  ui: {
    panel_expanded: true/false,
    fullscreen: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: {
    id: 1,
    currentUser: 2
  }
}
```