# Frontend Architecture

## Prototype Frontend

[[https://github.com/buzzbangorg/buzzbang-doc/blob/master/diagrams/buzzbang-prototype-frontend.png]]

The working frontend prototype is just a very simple frontend to the Solr index populated by the crawler.  There is just a single search box.

## Next Generation Frontend

[[https://github.com/buzzbangorg/buzzbang-doc/blob/master/diagrams/buzzbang-ng-frontend.png]]

The next generation frontend will still fetch search results from Solr, but will also pull the related saved Bioschemas markup from the MongoDB database, in order to produce structured search results with links to related registries and schema instances, such as those for databases.