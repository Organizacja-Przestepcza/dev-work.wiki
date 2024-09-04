
![Screenshot_20240904_212235](https://github.com/user-attachments/assets/013604c2-cb2c-4781-befb-6d1c753b7f2b)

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
