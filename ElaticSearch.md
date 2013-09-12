# Elastic Search #

## Index ##
    * Its like a virtual namespace that point to all the shards the data lives in these shards.
    * Shards are nothing but different databases we get after dividing our original database horizontally.


## Analysers (tokenizer + token filters) ##

    * Standard Analyzer
        * Standard tokenizer(makes tokens)
        * Lowercase filter(Quick -> quick)
        * English stemmer( jumped -> jump)
        * Stopwords filter(removes and, the etc.)


## Data ##
    
    
## Searching in Elastic search ##

* Searching will be done using the usual RESTfull api(web requests)
