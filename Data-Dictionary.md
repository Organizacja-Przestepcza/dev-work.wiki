
![Screenshot_20240905_034832](https://github.com/user-attachments/assets/60a2a320-1e7f-4182-84fd-385e678ce081)

### Chat
| Field | Description |
|---|---|
| name  | chat name |
| message_list | list of message IDs sent in a chat |
| user_list | list of user IDs in a chat |
| admin_list | list of user IDs who are admins |


### Message

| Field | Description |
|---|---|
| senderID | ID of a user that sends the message |
| receiverID | ID of a user that receives the message |
| replyID | ID of the message that is being replied to |
| content | text message |
| sendDate | date that the message was sent |
| readDate | date that the message was read |


### User

| Field | Description |
|---|---|
| username | name of a user |
| password | password stored as hash |
| email | email used to create the account |
| bio | short text about the user |
| bookmark_list | list of post IDs that are bookmarked |
| following_list | list of user IDs that the user is following |

### Post

| Field | Description |
|---|---|
| previousID | ID of a previous post |
| content | text content of the post |
| date | date that the post was posted |
| image_list | list of image URLs |
| upvote_list | list of user IDs that upvoted this post |
| downvote_list | list of user IDs that downvoted this post |
