### General
* `/`
    * `Splash`

### When logged out
* `/login`
    * `SessionForm`
* `/signin`
    * `SessionForm`

### When logged in
* `NavBar` - shown on the top of the page. Can search or click to toggle user's quick settings
* `ChannelList` - shown on the left side of the page with a list of channels
    * `/channel/:channelId` - show channel
    * `/channel/:channelId/thread/:threadId` - show thread within a channel. Thread displays on the right side of the page while main channel conversation is in the center
* `DirectMessageList` - shown on the left side of the page under the channels
    * `/directmesssage/:directMessageID` - show direct message
    * `/directmesssage/:directMessageID/thread/:threadId` - show thread within a direct message. Thread displays on the right side of the page while main direct message conversation is in the center

* `SidebarLinks` - shown on the left side of the page above the list of channels. Includes links to:
    * "Threads": `/threads` - show all threads
    * "All DMs": `/all-dms` - show all direct messages
    * "Channel Browser": `/browse-channels` - show all channels with search bar to search through them
* `UserProfile` - shown on the right side of the page. Can be unmounted and mounted.