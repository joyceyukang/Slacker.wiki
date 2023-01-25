# Redux Store Shape
```  
  session: {
    user: {
     [userId]: {
       userData
     },
    user_joined_channels: {
     [channelId]: {
      channelData
    }
   }  
  },

  Channels: {
    allChannels: {
      [channelId]: {
        channelData,
      }
    },
    singleChannel: {
      channelData,
      Owner: {
        ownerData,
      },
      Users: {
        [userId]: {
          userData
        },
      },
    },

  messages: {
    allMessages: {
      [messageId]: {
        messageData,
        user: {
          userData,
        },
        channel: {
          channelData,
        }
    }
    channelMessages: {
      [messageId]: {
        messageData,
        user: {
          userData,
        }
      },
    }
```