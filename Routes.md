# Routes

## HTML 
* `GET / StaticPagesController#root`



## Backend 
### `users`
* `POST  /api/artists` - sign up 
* 
### `session`
* `POST  /api/session` - log in 
* `DELETE /api/session` - log out  

### `track` 
* `POST  /api/tracks` - new track 
* `PATCH  /api/tracks/:track_id` - edit own track  
* `GET  /api/tracks/:track_id` - get track
* `DELETE  /api/tracks/:track_id` - delete own track

### `artist`
* `GET /api/artists/:artist_id` - get artist info / works
* `PATCH /api/artists/:artist_id` - edit own profile

### `album`
* `GET /api/album/:album_id` - get artist album
* `PATCH /api/album/:album_id` - edit own album

### `likes`
* `POST /api/tracks/:track_id/likes` - like
* `DELETE /api/tracks/:track_id/likes` - unlike



### `search` 
* `GET /api/search/:query_string







## `Frontend` 
* `#/` - splash page / feed
* `#/stream` logged in homepage



### `logged-in pages`
* `#/upload`
* `#/history` - full playback history
* `#/following` - all follows
* `#/likes` - liked tracks
* `#/collection` - overview (recent history, likes, following)
* `#/settings` 


### `artist pages`
* `#/:artist_name` - artist show page
* `#/:artist_name/albums` - artist album page
* `#/:artist_name/tracks` - artist tracks page
* `#/:artist_name/reposts` - artist reposts page
* `#/:artist_name/:track_name` - track show page
* `#/:artist_name/set/:album_id` - album page

### `misc`
* `#/charts` -top fifty
* `#/discover` - new tracks, featured, personalized suggestions based on likes / playback history
* `#/search?:search_term` 

## `Modal`
* login
