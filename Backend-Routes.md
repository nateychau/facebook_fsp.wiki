# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/:id` - returns user's profile, list of friends, and posts on their wall
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - edit user profile
* `DELETE /api/users/:id` - delete account
### `session`
* `POST /api/session` - login
* `DELETE /api/session` - logout
### `friend_requests`
* `POST /api/friend_requests` - send a friend request
* `DELETE /api/friend requests/:id` - delete a friend request
### `friendships`
* `POST /api/friendships` - create a new friendship 
* `DELETE /api/friendships/:id` - delete a friend
### `posts`
* `POST /api/posts` - create a post on a user's wall
* `DELETE /api/posts/:id` - delete a post
* `PATCH /api/posts/:id` - edit a single post
* `GET /api/posts` - returns all relevant posts (for newsfeed - will probably filter by `current_user`'s friends)
### `comments`
* `POST /api/comments` - create a comment on a post
* `DELETE /api/comments/:id` - delete a single comment 
* `PATCH /api/comments/:id` - edit a single comment

Note: All comments on a specific post will be included in the return value of a GET request for a single post
### `likes`
* `POST /api/likes` - like a post
* `DELETE /api/likes` - unlike a post
