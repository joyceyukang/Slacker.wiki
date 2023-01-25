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
    userChannel: {
      [channelId]: {
        channelData
      }
    }
    singleChannel: {
      [channelId] : {
        channelData
      },
      Owner: {
        ownerData,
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