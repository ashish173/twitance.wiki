**Facets:** basically categorize sentence on the basis of count word

**return** : the count of word

**when we apply facets on particular field we should not analyze that field , because as we want to get the aggregate reslut**

I simply create a twitter(index)-> twitter(type):
creation:
`{
"mappings": {
"hacker": {
"properties": {
"handle": {"type": "string"},
"hobbies": {"type": "string", "analyzer": "snowball"}}}}}`


{
"facets": {
"tweet": {
"terms": {"field": "tweet"},
"size": 10}}}

