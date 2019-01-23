# Sample State

```javascript
{
  entities: {
    notes: {
      1: {
        id: 1,
        title: "Title of note 1",
        body: "Body of note 1.",
        user_id: 11,
        notebook_id: 15,
        tag_ids: [1]
      },
      2: {
        id: 2,
        title: "Title of note 2",
        body: "Body of note 2.",
        user_id: 41,
        tag_ids: [2]
      }
    },
    notebooks: {
      15: {
        id: 15,
        title: "Title of notebook 15",
        user_id: 11,
        note_ids: [1]
      },
      18: {
        id: 18,
        title: "Title of notebook 18",
        user_id: 41,
        note_ids: [2]
      }
    },
    tags: {
      1: {
        id: 1,
        name: "Name of tag 1",
        note_ids: [1]
      },
      2: {
        id: 2,
        name: "Name of tag 2",
        note_ids: [2]
      }
    },
    users: {
      11: {
        id: 11,
        username: "user11",
        note_ids: [1],
        notebook_ids: [15]
      },
      41: {
        id: 41,
        username: "user41",
        note_ids: [2],
        notebook_ids: [18]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 11 }
}