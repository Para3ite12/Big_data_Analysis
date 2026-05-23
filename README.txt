Documentation
Loading: Data is ingested from movie.csv and rating.csv. inferSchema is used to ensure movieId and rating are treated as numeric types rather than strings.

Aggregation: The groupBy("movieId") function consolidates multiple user ratings into a single average per film.

Joining: An inner join is used to map the movieId to the descriptive title.

Filtering & Sorting: We use orderBy descending on average_rating to identify the highest-rated content.