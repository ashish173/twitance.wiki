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
    * All elasticsearch queries boil down to the task of restricting the result set, scoring, then sorting.
    * The main algorithm governing the scoring of documents is TFIDF (implemented in lucene).
    * Lucene’s general strategy is to first exclude all documents with no matches for search terms,\
      then rank the documents that do match.
    * A document’s score will be higher when:
        * The matched term is ’rare’, which is to say that it is found in fewer documents than other terms.
        * The term appears in the document at a greater frequency than other terms within the document.
        * If multiple terms are in the query and the document contains more of the query’s terms than other documents.
        * The field or document had a boost factor specified at index-time or query time.


## Limitation ##
Firstly elastic search is made for server based searching. So it can resolve the searching problems
But can't solve the problems for which RDBMS(relational database) is ** optimized **.
    * Executing two operations transactionally with rollback support.
    * Calculating how many items are left in the inventory
    * creating records that are guaranteed to be ** unique ** in all given term etc