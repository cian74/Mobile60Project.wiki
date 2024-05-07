#Watchlist Page

#loadRatings asynchronously loads the rating for each movie in the watchlist.

* checks if the rating is null for the movies in the watch list
* asigns rating to movie object which is then stored using the movie id

`for (const movie of this.watchlist) {
        const rating = await this.storage.get(`rating_${movie.id}`);
        //if a rating is found in storage, it updates the movies rating property
        if (rating !== null) {
          movie.rating = rating;
        }
      }`