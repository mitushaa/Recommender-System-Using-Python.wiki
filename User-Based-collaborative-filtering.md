## User-Based collaborative filtering

Before we learn the recommendation approach, the first step is to analyze the
data at hand. Let us analyze the data step-by-step as follows:
A collection of users who have interacted with the application
A movie catalog of all the available movies
We have individual users' ratings of movies

Note that each user has not rated all of the movies but only a few movies from
the entire catalog.
The first step is to find similar users for an active user and then suggest new
movies that this active user has not seen but similar users have seen.

This can be summarized in two steps:
1. Calculate the similarity between users using the rating information of the
movies.
2. For each active user, consider the movies that are not rated by them but
rated by other users. Predict the unknown ratings for the non-rated movies
for the active user.

In the preceding tabular data, let us recommend new movies to our active user,
Jack Mathews:
1. The first step is to look for similar users to Jack. We observe by looking at
the dataset that Gene Seymour and Mick Lasalle are very similar to Jack
Mathews.
2. The similarity between users is calculated based on the ratings given by
users. The most common approaches for calculating the similarity are
Euclidean distance aThe intuition behind using Euclidean distance is that we represent users, movies,
and ratings as points in a vector space with users on the x axis, movies on the y
axis, and ratings as points in vector space. Now that we have projected our data
into vector space, similarity or closeness between two points can be calculated
using Euclidean distance, and the Pearson correlation coefficient. The detailed
explanation for the similarity measuresnd the Pearson correlation coefficient.
3. For now we choose Euclidean distance to find the similarity calculation
given by the equation that follows:


In user-based collaborative filtering, there are a few downs sides:
The system suffers with performance if the user ratings are very sparse,
which is very common in the real world where users will rate only a few
items from a large catalog
The computing cost for calculating the similarity values for all the users is
very high if the data is very large
If user profiles or user inputs change quickly then we have to re-compute
the similarity values that come with a high computational cost
Item-based recommendation engines handle these shortcomings by calculating
similarity between items or products instead of calculating similarity between
users, thereby reducing the computational cost. Since the item catalog doesn't
change rapidly, we don't have to re-compute calculations very often.


