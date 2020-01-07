# Backend Routes
## `Users`
* `POST /api/users` - Sign up
* `GET /api/users/:id` - show searched user's info
## `Comments`
* `POST /api/users/comment/:id` - post a comment by logged in user (nested routes) 
* `DELETE /api/users/comment/:id` - remove a comment by logged in user (nested routes)
* `PATCH /api/users/comment/:id` - edit a comment by logged in user (nested routes)
## `Likes`
* `POST /api/likes` - like a comment
* `DELETE /api/likes` - unlike a comment
## `Tracks`
* `GET /api/tracks/:id` - show track page
## `Annotations`
* `POST /api/annotations` - create annotation
* `PATCH /api/annotations` - edit annotation
* `DELETE /api/annotations` - remove annotation

