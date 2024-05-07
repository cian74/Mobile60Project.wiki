# Details page

## Relevant code

### The Details page gets the movie details by passing in the movie id.

* Calls getMovieDetails in the apiService which returns movie details and sets in to 'movie' which is a signal.

`this.movieService.getMovieDetails(movieId).subscribe((movie) => { //subscribe executes observable
      console.log(movie);
      //sets movie details to signal
      this.movie.set(movie);`

### addToWatchlist adds movies to the watchlist and saves the watchlist to storage.

* It retrieves the watchlist from storage or initializes it if it doesn't exist.
* It checks if the currentMovie is already present in the watchlist by comparing IDs.
* If it is not already in the watchlist 'currentMovie' is added to the watchlist.
* Saves the watchlist to storage

      `const watchlist: MovieResult[] = (await this.storage.get('watchlist')) || [];
      const isAlreadyAdded = watchlist.some(movie => movie.id === currentMovie.id)

      if(!isAlreadyAdded) {
      watchlist.push(currentMovie);

      await this.storage.set('watchlist', watchlist);
      } else {
        this.showAlert = true;
        console.log('movie is already in watchlist')
      `