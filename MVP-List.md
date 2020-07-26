
**Project: Facebook Clone**

## Summary
MyFace is a social media site inspired heavily by the marginally more popular Facebook.  The site has a variety of features, chief of which include the user’s profile and “wall,” a system of associating different user-profiles called “friends,” posting, and a news feed. 

## Key Feature Set

### 1. Hosting on Heroku

### 2. User Authentication
* Users can sign up (`UsersController#create`), log in (`SessionsController#create`) and logout (`SessionsController#destroy`).
* Users are not able to access other features until signed in.
* Users are able to use a "demo login" to tour the site.

### 3. Profiles
* Users are able to view their profile (`UsersController#show`) to see certain details about their account. 
* Users are able to view their wall (i.e. a profile-specific news feed that tracks posts related to the user specifically).

### 4. Friends
* Users are able to add other users as “friends” (`FriendsController#create`).
* Users are able to remove certain users as friends (`FriendsController#destroy`). 
* Friends represent associated profiles that unlock certain inter-profile features like posting on another user's wall.

### 5. Posts & Comments
* Users can post textual or photographic content to their, or another user's, wall (PostsController#create). 
* Users are able to edit (`PostsController#update`) and delete (`PostsController#destroy`) their own posts. 
* Users have the option to comment on posts by leaving short messages associated with the post in question (`CommentsController#create`). 

### 6. News Feed
* Users can view a collection of posts on their news feed (`PostsController#index`).
* The news feed will consist of posts sampled from the user's friend-network.

### 7. Production ready README
* An exquisite README filled with many good words and perhaps some memes.