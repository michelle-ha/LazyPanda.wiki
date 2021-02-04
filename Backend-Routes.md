# Backend Routes

## HTML
* GET / StaticPagesController#root

## API Endpoints
### Users
* GET /api/users - returns the user information of displayed chirps and for the User Search feature
* POST /api/users - sign up
### Session
* POST /api/session - log in
* DELETE /api/session - log out
### Posts
* GET /api/posts- returns all posts (homepage)
* GET /api/posts/:id - returns a post
* POST /api/posts- creates a post
* PATCH /api/posts/:id - edits a post
* DELETE /api/posts/:id - removes a post
### Sections
* POST /api/sections- creates a section
* PATCH /api/sections/:id - edits a section
* DELETE /api/sections/:id - removes a section
### Comments
* POST /api/comments- creates a comment
* PATCH /api/comments/:id - edits a comment
* DELETE /api/comment/:id - removes a comment
### Votes
* POST /api/votes- vote for a post
* DELETE /api/votes/:id - un-vote for a post