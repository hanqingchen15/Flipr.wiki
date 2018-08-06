
API Endpoints
-----
#### `users` ####
+ `GET /api/users` - returns the user information of displayed photo, and for the photo/user search features?
+ `POST /api/users` - create new users

#### `session` ####
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `photos` ###
+ `POST /api/photos` - create and upload a new photo
+ `PATCH /api/photos/:id` - edit a previously uploaded photo
+ `GET /api/photos` - returns an index of all photos
+ `GET /api/photos/:id` - return a specific photo, found using the photo's id
+ `DELETE /api/photos/:id` - delete a specific photo

### `albums` ###
+ `POST /api/albums` - create a photo album
+ `PATCH /api/albums/:id` - modify a previously created photo album
+ `GET /api/albums` - returns an index of all the user's albums
+ `GET /api/albums/:id` - returns a specific album, found using the album's id
+ `DELETE /api/albums/:id` - deletes a specific album

### `comments` ###
+ `POST /api/photos/photo.id/comments` - create a new comment, nested under the photo it belongs to
+ `PATCH /api/comments/:id` - edit a previously submitted comment
+ `DELETE /api/comments/:id` - delete a comment

### `tags` ###
+ `POST /api/photos/photo.id/tags` - create a new tag, nested under the photo it belongs to
+ `GET /api/tag/:id` - shows all photos that has this particular tag
+ `PATCH /api/tags/:id` - edit a previously submitted tag
+ `DELETE /api/tags/:id` - delete a tag
