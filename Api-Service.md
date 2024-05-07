#Api Service

### getTopRatedMovies sends a http get request to the api endpoint tmdb. This returns an observable ApiResult.
this holds all movie results info.

`return this.http.get<ApiResult>(`${BASE_URL}/movie/popular?page=${page}&api_key=${API_KEY}`).pipe(
      delay(1200));`

### getMovieDetails