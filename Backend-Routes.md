# Backend Routes
## HTML
* `GET` / `StaticPagesController#root`
## API Endpoints
### users
* `POST` `/api/users` - sign up
### session
* `POST` `/api/session` - log in
* `DELETE` `/api/session` - log out
### movies
* `GET` `/api/movies` - returns index of movies
* `GET` `/api/movies/:id` - returns movie
### genres
* `GET` `/api/genres` - returns index of genres
* `GET` `/api/genres/:id` - returns a genre
### watch-list
* `GET` `/api/my-list` - returns all watchlists belonging to the user 
* `GET` `/api/my-list/:id` - returns a watchlist of user
* `POST` `/api/my-list` - create a new watchlist
* `PATCH` `/api/my-list/:id` - edit a watchlist
* `DELETE` `/api/my-list/:id` - delete a watchlist
