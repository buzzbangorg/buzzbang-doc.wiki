# Authors (please add if you update this document)

* justincc

# Background

These are the hardware requirements for large-scale Buzzbang (that is, an instance of the framework that crawls the entire known Bioschemas web).

As per the [[Overall Buzzbang Framework Architecture]], we can usefully split this up into four sections

1. Crawl requirements
1. Crawl storage requirements
1. Indexing requirements
1. Search and frontend requirements

We split things in this way since any particular use may be interested in only performing some aspects (e.g. just crawl and crawl storage if producing a common crawl for download, or just crawl, storage and indexing if search requirements are extremely simple.

We'll detail each of these requirements below.

# Requirements
## Crawl

Hardware resources beyond personal machines are necessary to perform the crawling itself.  These are probably quite modest - even crawling large chunks of the real web doesn't take too much resources (see https://news.ycombinator.com/item?id=17460749 for example).  On the plus side, our problem should be simpler than the general web since we can rely on co-operation by crawled sites, within reason (using sitemaps that reach all Bioschemas-annotated entries, we can assume that sites will not attempt to game the search engine, etc.).  On the negative side, we likely have to render a large number of webpages in headless browsers for biological databases that inject Bioschemas markup via Javascript.

So whilst crawling itself will be network bound, we may require considerable CPU to render the crawled pages.  Performance investigation work is ongoing.

### Bottom line
* Network bound (definite)
* CPU bound (possible)

## Crawl Storage

Considerable storage will be required for the crawl, and this will grow over time.  This applies even though we are likely to only storage the structured markup rather than the whole webpage, and normalized markup rather than also the originally scraped markup (this question is still being debated).  Large databases may also be memory-bound.

### Bottom line
* Storage bound (definite)
* Memory bound (possible)

## Indexing

For search, the crawl then needs to be indexed into a search application such as Solr or Elasticsearch (direct search of MongoDB may also be possible but we will not explore that here).  The storage requiements will resemble those for crawl storage but will probably be some fraction, as indexers will likely not index all fields.  So again, this will be storage and possible memory bound, though not to the same degree as crawl storage.

### Bottom line
* Storage bound (definite)
* Memory bound (possible)

## Search

This relates mainly to the user search frontend.  The requirements here are going to be very modest - enough to run a simple website and display results.

### Bottom line
* Not really bound by anything, just need any reasonably capable machine.

# General approach
To do the whole framework, one probably wants at least 3 machines.

* One to do the crawl itself, since this is network and possible CPU bound.
* One to store and crawl and the index, since these aspects are storage and possibly memory bound.
* One for the user frontend, which has very modest requirements but is easy to administer separately from the other systems.

Ideally, you start small and then grow capacity over time.  If this isn't possible, one might need a number of machines doing crawling and page rendering (though keep this to a single machine if at all possible).  For storage and frontend hopefully one can still get away with single machines.