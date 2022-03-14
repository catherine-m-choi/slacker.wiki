


```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "flat_pancake",       
      },
      2: {
        id: 2,
        username: "hungry_cat",
      },
      3: {
        id: 3,
        username: "leo_dragon",
      }
    },
    profiles: {
      1: {
        id: 1,
        title: "Data Analyst",
        phone: "718-123-4567",
        skype: null,
        realName: "Pan Smith",
        displayName: "Penny Smith",
        statusText: "Brb getting coffee",
        statusEmoji: null,
        statusExpiration: null,
        profilePictureUrl: null, 
        userId: 1,
        workspaceId: 1
      },
      2: {
        id: 2,
        title: "Software Engineer",
        phone: "718-123-4567",
        skype: null,
        realName: "Pan Smith",
        displayName: "Penny Smith",
        statusText: "On vacation",
        statusEmoji: null,
        statusExpiration: null,
        profilePictureUrl: null, 
        userId: 1,
        workspaceId: 2
      },
      3: {
        id: 3,
        title: "Accountant",
        phone: null,
        skype: null,
        realName: "Jane Doe",
        displayName: null,
        statusText: null,
        statusEmoji: null,
        statusExpiration: null,
        profilePictureUrl: null, 
        userId: 2,
        workspaceId: 2
      },
      4: {
        id: 4,
        title: "Operations Manager",
        phone: "646-321-7654",
        skype: null,
        realName: "Jonathan Lee",
        displayName: "Jon L",
        statusText: "In a meeting",
        statusEmoji: null,
        statusExpiration: null,
        profilePictureUrl: null, 
        userId: 3,
        workspaceId: 1
      }
    },
    workspace: {
      1: {
        id: 1,
        ownerId: 1,
        name: "WhichApp"
      },
      2: {
        id: 2,
        ownerId: 2,
        name: "Faceblock"
      }
    },
    channels: {
      1: {
        id: 1,
        workspaceId: 1,
        name: "general",
        topic: "General discussion",
        purpose: null
      },
      2: {
        id: 2,
        workspaceId: 2,
        name: "Accounting",
        topic: null,
        purpose: null
      },
      3: {
        id: 2,
        workspaceId: 2,
        name: "Ideas",
        topic: "Thinking of new strategies for upcoming financial year",
        purpose: "Discussing and brainstorming"
      }
    },
    conversations: {
      1: {
        id: 1,
        name: "Friday hangout",
        topic: null,
        purpose: null
      },
      2: {
        id: 2,
        name: "Accounting team",
        topic: null,
        purpose: null
      }
    },
    messages: {
      1: {
        id: 1,
        user_id: 1, 
        body: "Hi, hope you're doing well. Do you happen to have the meeting notes from earlier",
        messageable_id: 1,
        messageable_type: "conversation",
      },
      2: {
        id: 2,
        user_id: 2, 
        body: "Hi, I'm doing well. Sure, I'll send that over in a few",
        messageable_id: 2,
        messageable_type: "conversation",
      },
      3: {
        id: 3,
        user_id: 1, 
        body: "Great, thanks so much!",
        messageable_id: 3,
        messageable_type: "conversation",
      },
      4: {
        id: 4,
        user_id: 3, 
        body: "Hi crew, what do you all have going today?",
        messageable_id: "channel",
        messageable_type: 1,
      }
    },
    reactions: {
      1: {
        id: 1,
        message_id: 4,
        user_id: 2,
        name: "Excited"
      },
      2: {
        id: 2,
        message_id: 4,
        user_id: 3,
        name: "Happy"
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    channel: ["Channel name cannot be blank"]
  },
  session: { 
    currentUserId: 3 
  }
}
```