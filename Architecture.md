# Crawling

Crawling is pipelined in discrete stages.

<img src="https://github.com/buzzbangorg/buzzbang-doc/blob/master/diagrams/buzzbang-prototype-crawler.svg?sanitize=true">

[[https://github.com/buzzbangorg/buzzbang-doc/blob/master/static/buzzbang-arch-crawl-pipeline.png]]

**Step 1: Crawl**
The crawler gather candidate URLs to crawl from the initial starting point URLs.  Currently URL's are picked up from the page directly or by following a sitemap.xml.  The URLs are saved to a database.

**Step 2: Extract**
The URLs are visited to extract the JSON-LD and store this in the database.

**Step 3: Index**
The JSON-LD is indexed to a Solr instance.

Another crawl architectural diagram showing a bit more detail.

[[https://github.com/buzzbangorg/buzzbang-doc/blob/master/static/buzzbang-arch-1.png]]

# Frontend

A very simple diagram of the frontend

[[https://github.com/buzzbangorg/buzzbang-doc/blob/master/static/buzzbang-arch-frontend.png]]