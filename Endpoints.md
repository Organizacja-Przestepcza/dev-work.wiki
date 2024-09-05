## Base URL

`https://api/` // TODO: buy a domain name :smiley: 

## Posts

### Get posts
`GET /posts/`

Parameters: 

* `offset`
* `limit`
* `id`

Examples:

`/posts/offset=0&limit=10`

### Create a new post
`POST /posts`

### Update a post

`PUT /posts/`

Parameters:
* `id`

## Users

### Get users
`GET /users`

Parameters: 

* `id`
* `name`

### Create a new user
`POST /users`

### Update a user

`PUT /users/`

Parameters:
* `id`

## Messages

### Get messages

`GET /messages/`

Parameters: 

* `offset`
* `limit`

### Send a message

`POST /messages`

### Update a message
`PUT /messages/`
* `id`

## Chat

### Get chats

`GET /chats/`

Parameters:

* `id`
* `name`

### Create a chat

`POST /chats`

### Update chat property

`PATCH /chats/`

Parameters:
* `id`


