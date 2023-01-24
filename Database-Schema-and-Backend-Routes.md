# Database Schema

![slack_schema](https://github.com/joyceyukang/Capstone-Project/blob/main/images/Untitled%20(1).png?raw=true)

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

## Direct Messages

`GET /api/dms/`

* Returns all the existing dms

`GET /api/dms/:id`

* Returns a single dm

`POST /api/dms/`

* Creates a new dm

`PUT /api/dms/`

* Edits a dm

`DELETE /api/dms/`

* Deletes a dm