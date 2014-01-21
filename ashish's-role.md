## Advanced Search functionality ##
* We count the number of words in tweets and rank it according to the count.
* In this approach most of the time we get words that are not of good quality.
* Example of such words can be words that do not represent the search term properly.
* For search term "milky way" such words can "porn", anything that has no relation with the milky way "chocolate", or "astronomical galaxy"
* The purpose of using advanced search is to offer better suggestions to the user if we get bad results by counting the number of words in the tweets.
* Aim in this is to give users the tags which they feel are related or not related to key search results.
* We have to come up with tags that are relevant to the user so that users are able to decide.

### How to do it? ###
* We'll have a seed list which will be words that are related to the 

## Profile management ##
* Profile management is basically storing the refined search results once the user has clicked and is satisfied with the search results.
* This needs to be done in order to understand the relationship between the search term and the tags that were returned from elastic search and rate them according to relevance.
* This also includes storing search data with respect to users.
* More research on this needs to be done.

## Analytic of data ## 
* Data stored should be analyzed so as to use this information to offer better suggestions.