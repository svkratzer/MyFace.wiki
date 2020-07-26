## HTML
* `GET /` - Renders `root.html.erb` through StaticPagesController#root

## API Endpoints

### users
* `GET /api/users/:id` - Returns data for a specific user (i.e. for displaying a profile)
* `GET /api/users` - Returns data for all users (i.e. for the 'search' dropdown)
* `POST /api/users` - Creates a new user (i.e. for the signup form)

### session
* `POST /api/session` - Sets the `session_token` in the client's cookie (i.e. logs the user in)
* `DELETE /api/session` - Sets the `session_token` in the client's cookie to `nil` (i.e. logs the user out)

### friends
* `POST /api/friends` - Creates a new association between two users in the `friends` table (i.e. for adding a friend)
* `DELETE /api/friends` - Deletes an association between two users in the `friends` table (i.e. for removing a friend)

### posts
* `GET /api/:user_id/posts` - Returns all of the posts associated with a user (i.e. for displaying posts on a user's wall and/or news feed)
* `POST/api/posts` - Creates a new post (i.e. to be rendered on the current user's wall, a friend's wall, or the news feed)
* `UPDATE/api/posts` - Updates a post with some new `body` (i.e. editing the textual content of a post)
* `DELETE/api/posts` - Deletes a post (i.e. for removing some post that the current user has authored)

### comments
* `GET /api/:post_id/comments` - Returns all the comments associated with a post (i.e. for displaying comments on a given post)
* `GET /api/:comment_id/comments` Returns all the comments associated with a parent comment (i.e. for displaying replies on a given comment)
* `POST/api/comments` - Creates a new comment on a post or parent comment (i.e. for commenting on posts or replying to comments)
* `UPDATE/api/comments` - Updates a comment with some new `body` (i.e. for editing the textual content of a comment)
* `DELETE/api/comments` - Deletes a comment (i.e. for removing some comment that the current user has authored)

### reacts
* `POST /api/reacts` - Creates a new react (i.e. for reacting to a post or comment)
* `UPDATE /api/reacts` - Updates a react's `emoji_type` (i.e. for changing the emoji displayed)
* `DELETE /api/reacts` - Deletes a react (i.e. for "un-reacting" to a post or comment)

**QUESTION FOR KAFELE WHEN YOU SEE THIS:** I'm not sure I'll need it, but how would one go about creating a nested route for a resource with polymorphic associations? Would it be like `GET /api/:reactable_type/:reactable_id/reacts`?
