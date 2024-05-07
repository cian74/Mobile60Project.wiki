#Api Service

### getTopRatedMovies sends a http get request to the api endpoint tmdb. This returns an observable ApiResult.
this holds all api results info. such as pages, results.

`return this.http.get<ApiResult>(`${BASE_URL}/movie/popular?page=${page}&api_key=${API_KEY}`).pipe(
      delay(1200));`

### getMovieDetails gets the movie details for each movie based on id. eg budget, title, release date.

`getMovieDetails(id: string): Observable<MovieResult> {
    return this.http.get<MovieResult>(`${BASE_URL}/movie/${id}?api_key=${API_KEY}`);
  }`

### searchMovies executes a search query by taking in the search Term and doing a http get request where the query is the searchTerm inputted by the user

`searchMovies(searchTerm: string): Observable<ApiResult> {
    return this.http.get<ApiResult>(`${BASE_URL}/search/movie?query=${searchTerm}&api_key=${API_KEY}`);
  }`
