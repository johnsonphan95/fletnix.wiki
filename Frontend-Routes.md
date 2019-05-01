## Frontend Routes

Our components are organized as follows:

* `Root`
  * `App`
     * `NavBar`
     * (main component goes here)
     * `Footer`
The following routes, defined in `App`, will render components between `NavBar` and `Footer`.
* `/`
  * `Splash`
* /login 
  * `SessionForm`
* /signup
  * `SessionForm`
* /browse
  * `GenreIndex`
  * `GenreIndexItem`
  * `MovieItem`
* /browse/movies/genre/:id
  * `GenreIndexItem`
  * `MovieItem`
* /browse/my-list
  * `ListIndex`
  * `ListItem`
  * `MovieItem`
* /browse/my-list/:id
  * `ListItem`
  * `MovieItem`
* /watch/:movieId
  * `MovieItem`