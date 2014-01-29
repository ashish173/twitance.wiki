### Twitter offers advanced search functionality ###
* Boolean
* Subtractive 
* Sentiment based
* By Time search

Detailed description
#### Boolean ####
* AND, OR, EXACT PHRASE
* AND : by default all the term used will be treated as they have an AND operator in b/w them.
* OR : Either of the terms present will be shown, or Both terms.
* EXACT PHRASE : to match the exact phrase we can put the whole term in Quotes "Search term".

#### Subtractive ####
* We can specify words we do not want to see in the search results.
* Tweets containing such words will not appear in search results.
* we can add as many words we want.
* Eg. For shahrukh khan -deepika -Big-B, we did not get results containing deepika and Big-B


#### Sentiment based ####
* When we search on twitter we get results containing both the positive sentiments and negative sentiments.
* Users can specify what sentiments they are expecting in the tweets.
* This is mostly the case with politics and in case of famous personalities.
* Results for "Narendra Modi" have both emotions so a supporter may want to search for positive sentiments while opposition will want to check out the negative sentiments results.

#### By Time ####
* It's very useful in searching when we are only interested in results in time frame not older than say yesterday. 

#### Some handy ways to refine search in twitter ####
* suffix the search term with -RT to get the results which do not contain retweets.
* If you want to see only those tweets that have links suffix it with  "filter:links".
* Tweets from a certain users suffix the search term with "from:username".
* We can also search for sentiment categorized tweets by adding suffix as :(, :), ? for negative, positive and question.
* 

## Building the URL for advanced queries ##


### Url Encoding ###
* Url has to be encoded before sending the query result to twitter.
* 

### Where i could use Advanced Search ###
I got to know that stack exchange has released their android app, and since they have a twitter account i wanted to retweet that tweet which notified about the app release.

I went to thier stack exchange twitter account but could not find the tweet manually.
I then tried advanced search on twitter website.

First try : Query : stack exchange android app.
Result : The results were not satisfactory but still i was able to get a tweet which was talking about andriod app for stack exchange.
I Retweeted [this](https://twitter.com/MigoKed/status/428482839794167808) tweet.

But i specifically wanted the tweet which was sent out from the official stack exchange account so tried a stunt, I added the from:stackexchange as suffix to the query term.
Query : stack exchange android app from:stackexchange

After this i got exactly the result i wanted. A single tweet from stackexchage account.. Yaay!!!
I retweeted the [tweet](https://twitter.com/StackExchange/status/427885254071025664).

After that i treid one more stunt which was not required. I prefixed the previous search query with filter:nolinks
Result : null set.

This happened because the original tweet from stackexchange did contain a link.

Here is a final Query link to twitter[ Query](https://twitter.com/search?src=typd&q=stack%20exchange%20android%20app%20from%3Astackexchange%20filter%3Alinks)