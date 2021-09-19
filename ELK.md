# ElasticSearch

 - **Basics**
   - It provides a distributed, multitenant-capable full-text search engine with an HTTP web interface and schema-free JSON documents.
   - Its fast because it uses Inverted index for faster json documents search.
   - Terminologies mapping => Index -> Table, JSON Doc -> Table row, Indexing -> Insert data.
<img width="1395" alt="Screenshot 2021-09-19 at 9 30 42 AM" src="https://user-images.githubusercontent.com/33754197/133915269-f7bd8e52-3cdb-40bc-a6c9-2803dcb992d3.png">

<img width="1379" alt="Screenshot 2021-09-19 at 11 28 54 AM" src="https://user-images.githubusercontent.com/33754197/133917190-c38e1836-37c5-4ca0-934d-466e0feb63eb.png">

 - **Elastic Search commands** :
   - Get ElasticSearch info: `curl -i -XGET 'localhost:9200'`
   - `POST <index>/_doc/<doc_ID>` : Add new document to index. doc_ID is optional, otheriwse ES will generate it.
   - `PUT <index>/_doc/<doc_ID>`: Update existing document.
   - `GET <index>/_doc/<doc_ID>`: Get the document by doc id.
   - `GET <index>/_search`:  Gets all documents belonging to the index.
   - `GET <index>`: Retrieves info about the index.
   - `HEAD <index>/_doc/<doc_ID>`: Check if doc exists
   - `POST _bulk`: Bulk data post to ES.
   - GET `<index>/_search?q=<search_text>` : Searches for all documents having search text.
   - ES DSL examples:
    <img width="456" alt="Screenshot 2021-09-19 at 11 45 43 AM" src="https://user-images.githubusercontent.com/33754197/133917505-90daf108-f49c-4fbd-8e46-7a439153b2b0.png">

  - Create new index with settings and mapping:
```
  PUT /aar
{
  "settings": {
    "number_of_replicas": 1
  }, 
  "mappings": {
    "properties": {
      "timestamp": {"type": "date"},
      "name" : {"type": "text"}
    }
  }
}
```

