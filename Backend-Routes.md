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
* `GET` `/api/movies/:id` - returns selected movie
### genres
* `GET` `/api/genres/:id` - returns movies of selected genre
### watch-list
* `GET` `/api/watchlist/` - returns watchlist with movies belonging to this list
