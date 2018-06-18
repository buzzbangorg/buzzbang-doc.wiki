# Backend Architecture

## Prototype Crawler
[[https://github.com/buzzbangorg/buzzbang-doc/blob/master/diagrams/buzzbang-prototype-crawler.png]]

The prototype crawler takes a pipeline approach with the following stages.

**Step 1: Gather URLs**
The crawler gathers candidate URLs to crawl from the initial starting URLs.  The prototype crawler picks up URLs purely by following sitemaps or as the URL given directly (i.e. it does no link crawling).  The URLs are saved to the SQLite crawl database

**Step 2: Extract markup**
The URLs are visited to extract Bioschemas markup.  This is stored in the crawl database.

**Step 3: Index markup**
The markup is read from the crawl database and indexed in Solr.

Another crawl architectural diagram showing a bit more detail.

[[https://github.com/buzzbangorg/buzzbang-doc/blob/master/static/buzzbang-arch-1.png]]

## NG crawler
[[https://github.com/buzzbangorg/buzzbang-doc/blob/master/diagrams/buzzbang-ng-crawler.png]]

In contrast to the prototype crawler, the NG crawler performs scraping with the Scrapy framework rather than via hand-crafted code, and uses a MongoDB database instead of SQLite to store crawl information.  In the future, it may have to crawl webpages for links as well as using the sitemap.xml, and headlessly render webpages in order to extract markup from some sites.

# Frontend

A very simple diagram of the frontend

[[https://github.com/buzzbangorg/buzzbang-doc/blob/master/static/buzzbang-arch-frontend.png]]