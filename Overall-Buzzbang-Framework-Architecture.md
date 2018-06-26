[[https://github.com/buzzbangorg/buzzbang-doc/blob/master/diagrams/overall-buzzbang-architecture.png]]

The arrows indicate data flow.

The idea is that there can be different crawler implementations for different purposes (e.g. scraping known pages only, doing headless rendering, etc.) which all feed into a [[MongoDB database with a common format|MongoDB Common Format]] for storing the markup.  Applications can then use this crawled markup for different purposes.  In the diagram we show examples such as 

* Indexing to Solr for a general search frontend
* Indexing to ElasticSearch for another existing application to use
* Giving access to an app that wants to use crawled data in some other way (e.g. an app constructing a knowledge graph)
* Exporting the crawled markup in Common Crawl format for others to download and use.

These flows are for example only, actual applications may have more complex flows (e.g. a crawler may both export to MongoDB but also populate a search index directly if it so chooses).