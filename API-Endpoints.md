## Root

GET / 
Loads React App

1. ## USERS

* GET 
 api/users (Gets all users)
 
* PATCH
api/users/:id (Allows the update of a users profile)

* POST
api/users (Creates new user)

* DELETE
api/users/:id (Allows the user to delete their account)

* GET
api/users/:id (Gets a specific user by id)


2. ## POSTS

* GET 
 api/posts (Gets all posts)
 
* PATCH
api/posts/:id (Allows the update the body of a post)

* POST
api/posts (Creates new post)

* DELETE
api/posts/:id (Allows the user to delete their post)

* GET
api/posts/:id (Gets a specific post by id)


3. ## TAGS

* GET 
 api/tags (Gets all tags)

* POST
api/tags (Creates new tag)

* GET
api/posts/tags/:id (Gets a specific post that has a specific tag id)


4. ## LIKES

* GET 
 api/likes/posts (Gets all likes on a post)
 
* PATCH
api/likes/:id (Allows the user to unlike or re-like)

* POST
api/like (Adds new like to post)

* GET
api/like/:id (Gets a specific post by id)


5. ## FOLLOWERS

* GET
api/followers/users (Gets all followers for a user)

* GET
api/followers/users/:id (Gets follower for a user)

* POST
api/followers (Adds a new follower to a user)

* DELETE
api/followers/users/:id (Allows the user to unfollow another user)




