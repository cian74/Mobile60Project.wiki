# MovieList page

## Relevant code


### The Movielist Page main function is to load movies.


## The function loadMovies loads the movies when the page is initially opened.

`if(!event) {
      this.isLoading = true;
    }`

* The function getTopRatedMovies is called from the apiService. isLoading is set to false and the scroll event is completed

`this.movieService.getTopRatedMovies(this.currentPage).pipe(
      finalize(() => { // finalizes observable.- completes scroll event
        //stops the scroll event
        this.isLoading = false;
        if(event) {
          event.target.complete();
        }
      }),`

* .subscribe is called which executes the observable in the apiService. The results are push to movies and saved to filtered movies to handle the search function.

* It then checks if the search bar is empty. If it isnt, the filtered movies are saved to 'filteredMovies' and a .slice is called to cull the amount of movies displayed.

`this.movieService.getTopRatedMovies(this.currentPage).pipe(
      finalize(() => { // finalizes observable.- completes scroll event
        //stops the scroll event
        this.isLoading = false;
        if(event) {
          event.target.complete();
        }
      }),`
 
* Then does a check to see if the currentpage is equal to the total pages if they are, the scroll is disabled. (stops infinite loading)

`if(event) {
          event.target.disabled = res.total_pages === this.currentPage;;
        }`

## The function searchMovies is called when a search term is entered to the search bar.

* If the search term is not empty, it extracts the IDs from the filteredMovies array.

* It calls the searchMovies method of the movieService and subscribes to the observable returned by it.

* If the search is successful, it takes the first three results from the response and assigns them to the filteredMovies array.

* If the search is cleared it resets all the variables

`const searchTerm = event.detail.value.toLowerCase();
    if (searchTerm.trim() !== '') {
      // Extracting ids from filteredMovies array
      const movieIds = this.filteredMovies.map(movie => movie.id);
      this.movieService.searchMovies(searchTerm).pipe(
        catchError((err: any) => {
          console.log(err);
          this.error = err.error.status_message;
          return [];
        })
      ).subscribe({
        next: (res) => {
          this.filteredMovies = res.results.slice(0, 3);
        }
      });
    } else {
      this.filteredMovies = [];
      this.searchTerm = '';
      this.loadMovies();
    }`
