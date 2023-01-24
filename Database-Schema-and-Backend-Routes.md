# Database Schema

![slack_schema](https://github.com/joyceyukang/Capstone-Project/blob/main/practice-for-week-19-python-project-skeleton/images/Untitled%20(1).png?raw=true)

## Users

`GET api/users/`

* Returns all users information

`GET /api/users/:id`

* Returns single user information

## Session

`GET /api/auth/`

* Returns the information for the logged in user

`POST /api/auth/signup`

* Signs up new user

`POST /api/auth/login`

* Logs in user

`DELETE /api/auth/`

* Logs out user

## Channels 

`GET /api/channels/`

* Returns all the existing channels

`GET /api/channels/:id`

* Returns a single channel

`POST /api/channels/`

* Creates a new channel

`PUT /api/channels/`

* Edits a channel

`DELETE /api/channels/`

* Deletes a channel

## Messages

`GET /api/messages/`

* Returns all the existing messages

`GET /api/messages/:channel_id`

* Returns messages associated to the channel id

`GET /api/messages/:channel_id/:message_id`

* Returns a single message associated to the channel id

`POST /api/message/:channel_id`

* Creates a new message

`PUT /api/message/:channel_id`

* Edits a message

`DELETE /api/messages/:channel_id/:message_id`

* Deletes a message