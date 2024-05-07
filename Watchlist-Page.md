# Watchlist Page

###  loadRatings asynchronously loads the rating for each movie in the watchlist.

* checks if the rating is null for the movies in the watch list
* asigns rating to movie object which is then stored using the movie id

`for (const movie of this.watchlist) {
        const rating = await this.storage.get(`rating_${movie.id}`);
        //if a rating is found in storage, it updates the movies rating property
        if (rating !== null) {
          movie.rating = rating;
        }
      }`
### rateMovie assigns the rating input to movie objects

* checks if the returned rating is null
* asigns rating to movie object which is then stored using the movie id

`const rating = await this.showRatingPrompt();
      if (rating !== null) {
        movie.rating = rating;
        await this.storage.set(`rating_${movie.id}`, rating);
        if (Capacitor.isNativePlatform()) {
          Keyboard.show();
        }
      }`