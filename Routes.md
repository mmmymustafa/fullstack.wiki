# Frontend Routes
* `/signup`
* `/login`
* `/news` - homepage
* `/users/:userId` - user page
* `/artist` - artist's page
* `/artist/:albumId` - show album page of an artist
* `/artist/album/:trackId` - show track of an album
* `/album/comment/new` - post a comment about an album
* `/track/comment/new` - post a comment about a track
* `/track/annotation/new` - create annotation on a lyrical piece of a track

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
## `Annotation`
* `POST /api/annotations` - create annotation
* `PATCH /api/annotations` - edit annotation
* `DELETE /api/annotations` - remove annotation

--- this is not complete more to come ---
