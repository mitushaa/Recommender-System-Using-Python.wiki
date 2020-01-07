## Item-Based collaborative filtering

Item-based collaborative filtering
In item-based collaborative filtering recommender systems, unlike user-based
collaborative filtering, we use similarity between items instead of similarity
between users. The basic intuition for item-based recommender systems is that if
a user liked item A in the past they might like item B, which is similar to item A:

Disadvantages
This approach is computationally expensive as all the user, product, and
rating information is loaded into the memory for similarity calculations.
This approach fails for new users where we do not have any information
about the users. This problem is called the cold-start problem.
This approach performs very poorly if we have little data.
Since we do not have content information about users or products, we
cannot generate recommendations accurately based on rating information
only.