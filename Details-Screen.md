# Details Screen
The details screen contains details for a particular film.

## Information
Content consists of: movie wallpaper, title, rating, genres, date released and description.

https://developers.themoviedb.org/3/movies/get-movie-details

GET /movie/{movie_id}

## Trailers Section 
Trailer videos are rendered with webviews displaying embedded youtube videos.
Viewport size adjusts according to screen width.

https://developers.themoviedb.org/3/movies/get-movie-videos

GET /movie/{movie_id}/videos

Documentation on web app screen sizes:

https://developer.android.com/guide/webapps/targeting.html

## Reviews Section
Reviews section displays the first page of reviews inside a recycler view.

https://developers.themoviedb.org/3/movies/get-movie-reviews

GET /movie/{movie_id}/reviews