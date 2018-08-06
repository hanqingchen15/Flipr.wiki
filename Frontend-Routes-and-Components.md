Frontend Routes
-----
The Frontend routes for Flippr is organized as follows:
+ `root`
  + `App`
    + `NavBar`
    + `Main Body`
    + `Footer`

NavBar
-----
+ `Navigation Bar`
  + `/login`
    + `SessionForm`
  + `/Sign Up`
    + `SessionForm`

Users
-----
+ `UserShowContainer`, `SessionForm`
  + Route: `users/${user.Id}`

Session
-----
+ `SessionShowContainer`, `SessionForm`
  + Route: `/login` + `/sign_up`

Photos
-----
+ `PhotoIndex`
  + Route: `/photoIndexItem`
+ `PhotoShow`
  + Route: `/photo/${photo.id}`

Album
-----
+ `AlbumIndex`
  + Route: `/albumIndexItem`
+ `AlbumShow`
  + Route: `/album/${album.id}`

Tags
-----
+ `TagIndex`, `TagShow`
  + Route: `/tags/${tag.id}`