##**Snowball:**##
Snowball analyzer uses standard tokenizer with standard filter, lowercase filter, stop filter, and snowball filter. 
* Stopwords under snowball include http://snowball.tartarus.org/algorithms/english/stop.txt
* Under stop words setting....remove_trailer should be put to false in order to not ignore the last term of a search if it is a stop word. This is very useful for the completion suggester as a query like green a can be extended to green apple even though you remove stop words in general. Defaults to true.
*Algorithm Link = http://snowball.tartarus.org/algorithms/porter/stemmer.html
* Snowball conversions     
 * SSES		->		 SS
 * IES		->		 I
 * SS		->		 SS
 * S		->		

**Facets:** basically categorize sentence on the basis of count word

**return** : the count of word

**when we apply facets on particular field we should not analyze that field , because as we want to get the aggregate result**

I simply create a twitter(index)-> twitter(type):

**creation** :

`{
"mappings": { 
"hacker": { 
"properties": { 
"handle": {"type": "string"},
"hobbies": {"type": "string", "analyzer": "snowball"}}}}}`


**now insert some tweets**
**case 1:(when tweet field is analyzed with snowball analyzer)**

Applying facets query on tweet field
construction of query -> 1. facet_name then type of facet(to be applied) and lastly describe fields on which it is applied

`{
"facets": {
"facet_name": {
"terms": {"field": "tweet"}}}`


**changing the analyzer**
1. Never use **snowball** analyzer with __type__ = "custom"

2 before changing the settings use close the current index first
**post /index/_close

3 then put /index/_settings
`{
    "index": {
        "analysis": {
            "analyzer": {
                "rohit_analyzer": {
                    "type": "snowball",
                    "tokenizer": "snowball",
                    "language" : "English",
                    "stopwords" : ["you", "me", "t.co", 
                    "http", "rt", "and", "have"]}}
        }
    }
}`

4. now put /index/_open

`
{
  "query":  
    {"multi_match": 
      {"query":"ruby","fields":["tweet"
,"description","name"]}},"size": 100,
     "facets": {
       "genre": {
         "terms": {"fields": ["tweet", "description,name"]}
       }}}

`
Now enjoy,
If using type = custom and analyzer = snowball, you will get a lots of weird errors and exceptions
Enjoy





