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
      },
      3: {
        id: 3,
        name: null,
        topic: null,
        purpose: null
      }
    },
    messages: {
      1: {
        id: 1,
        userId: 1, 
        body: "Hi, hope you're doing well. Do you happen to have the meeting notes from earlier",
        messageableId: 3,
        messageableType: "conversation",
        replyCount: null,
        replyUsers_count: null,
        replyUserIds: null,
        latestReply: null,
        childMessageIds: null,
        createdTime: 1647307321.9, 
        updatedTime: 1647307321.9
      },
      2: {
        id: 2,
        userId: 2, 
        body: "Hi, I'm doing well. Sure, I'll send that over in a few",
        messageableId: 3,
        messageableType: "conversation",
        replyCount: null,
        replyUsers_count: null,
        replyUserIds: null,
        latestReply: null,
        childMessageIds: null,
        createdTime: 1647307830.1, 
        updatedTime: 1647307830.1
      },
      3: {
        id: 3,
        userId: 1, 
        body: "Great, thanks so much!",
        messageableId: 3,
        messageableType: "conversation",
        replyCount: null,
        replyUsers_count: null,
        replyUserIds: null,
        latestReply: null,
        childMessageIds: null,
        createdTime: 1647308123.5, 
        updatedTime: 1647308123.5
      },
      4: {
        id: 4,
        userId: 3, 
        body: "Hi everyone, what is everyone's agenda for today?",
        messageableId: 2,
        messageableType: "channel",
        parent_message_id: null,
        replyCount: 2,
        replyUsers_count: 2,
        replyUserIds: [2, 3], // max 5 for displaying profile pic avatar
        latestReply: 1647306927.1,
        childMessageIds: [5,6],
        createdTime: 1647306927.1, 
        updatedTime: 1647306927.1
      },
      5: {
        id: 5,
        userId: 3, 
        body: "Going to be in a meeting with some advertisers this morning!",
        messageableId: 2,
        messageableType: "channel",
        parent_message_id: 4,
        replyCount: null,
        replyUsers_count: null,
        replyUserIds: null,
        latestReply: null,
        childMessageIds: null,
        createdTime: 1647307265.7, 
        updatedTime: 1647307265.7
      },
      6: {
        id: 6,
        userId: 3, 
        body: "Working on clearing some JIRA tickets",
        messageableId: 2,
        messageableType: "channel",
        parent_message_id: 4,
        replyCount: null,
        replyUsers_count: null,
        replyUserIds: null,
        latestReply: null,
        childMessageIds: null,
        createdTime: 1647307865.7,
        updatedTime: 1647307923.2
      },
    },
    reactions: {
      1: {
        id: 1,
        messageId: 4,
        userId: 2,
        name: "Excited"
      },
      2: {
        id: 2,
        messageId: 4,
        userId: 3,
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