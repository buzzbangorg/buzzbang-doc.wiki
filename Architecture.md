The following flow diagram best describes the code structure of the current Buzzbang project.
[Diagram](https://drive.google.com/file/d/1bFRgHnitRUEOFvKTIHbOu70lCmYsPUsl/view?usp=sharing)

**Step 1: Crawling the webpages**
The current crawler enlists the links specified as input or crawls down the sitemap and saves the individual links in an Sqlite database. 

**Step 2: Extracting the JSON-LD content from webpages**
The links are then visited one by one and the JSON-LD data is saved again in a different table of the same database. Provision to dump the data in compressed JSON-LD form has also been provided. 

**Step 3: Extracting the JSON-LD content from webpages**
The extracted data from the database is indexed in a Solr core. To ensure that each entry in the core is unique, each data point is indexed with a 256-bit key generated from the JSON-LD string using SHA hashing function.