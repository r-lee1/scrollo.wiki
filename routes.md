## Routes

### HTML
* GET / StaticPagesController#root

### API Endpoints

**users**

POST /api/users - sign up

**session**

POST /api/session - log in

DELETE /api/session - log out

**posts**

GET /api/posts - returns relevant posts (filtered by data/params)

GET /api/posts/:id - returns post

POST /api/posts - creates a post

PATCH /api/posts/:id - edit a post

DELETE /api/posts/:id - remove a post

**likes**

POST /api/likes/:id - like a post

DELETE /api/likes/:id - unlike a post

**follows**

POST /api/follows/:id - follow a user

DELETE /api/follows/:id - unfollow a user

### Frontend Routes

* /login
* /signup
* /dashboard - post feed, homepage
* /posts/new - create a post
* /posts/:postId - show post
* /posts/:postId/edit - update a post
* /posts/:postId/likes - like/unlike a post
* /users/:userId/follows - follow/unfollow a user