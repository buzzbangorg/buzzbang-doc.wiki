# Introduction
This is a page to capture thoughts about the Buzzbang MongoDB Common format (see [[Overall Buzzbang Framework Architecture]] for more details).

# The format
The structure has yet to be decided.  One possibility (currently done by Buzzbang-NG crawler, is to add fields directly to the metadata.  For instance, from a [Biosamples dataset page](https://www.ebi.ac.uk/biosamples/samples)

```
{
  "@context": "http://schema.org",
  "@type": "Dataset",
  "datetime": "2018-06-07T10:39:12.445037038+01:00",
  "description": "BioSamples stores and supplies descriptions and metadata about biological samples used in research and development by academia and industry. Samples are either 'reference' samples (e.g. from 1000 Genomes, HipSci, FAANG) or have been used in an assay database such as the European Nucleotide Archive (ENA) or ArrayExpress.",
  "includedInDataCatalog": {
      "@id": "https://www.ebi.ac.uk/biosamples",
      "@type": "DataCatalog"
  },
  "name": "Sample collection",
  "url": "https://www.ebi.ac.uk/biosamples/samples"
}
```

where `datetime` in inserted by the crawler itself.

The pros of taking this approach is that it keeps MongoDB querying simple (e.g. if we wanted to pull all structures for Datasets we can simply query without needing to know any Buzzbang specific structure, providing all the markup is normalized).  The cons is that we may overwrite information in the markup.  If we decide this is the best approach, we could use some marker for added metadata pairs (e.g. `"__datettime__": "2018-06-07T10:39:12.445037038+01:00"`) which is extremely unlikely to clash with any markup.  This is similar to the approach taken by the JSON-LD spec where anything starting with @ is regarded as a reserved word, though they have the advantage of being able to recommend this via their spec.

Another approach, proposed by Ricardo, is to put the crawled markup into a schema field and have the crawler metadata outside it, like so

```
{
   "schema": {
       "@context": "http://schema.org",
       "@type": "Dataset",
       "description": "BioSamples stores and supplies descriptions and metadata about biological samples used in research and development by academia and industry. Samples are either 'reference' samples (e.g. from 1000 Genomes, HipSci, FAANG) or have been used in an assay database such as the European Nucleotide Archive (ENA) or ArrayExpress.",
       "includedInDataCatalog": {
           "@id": "https://www.ebi.ac.uk/biosamples",
           "@type": "DataCatalog"
       },
       "name": "Sample collection",
       "url": "http://wp-p1m-41.ebi.ac.uk:8081/biosamples/samples",
   },   
   "datetime": "2018-06-07T10:39:12.445037038+01:00"
}
```

where `schema` contains the schema data and `url`, `datetime` are crawler added metadata.  This is probably the cleaner way to go and does not overly complicated MongoDB queries (you just need to know that the markup is within the schema field).

However, we have yet to make a definitive decision.  We also still need to agree on the metadata fields and their format.

# Canonicalization of crawled markup
## JSON-LD
There are many ways of representing the same thing in JSON-LD.  For instance all these forms of Person data are equivalent (taken from the [JSON-LD Playground](https://json-ld.org/playground/)).

### Compact
```
{
  "@context": "http://schema.org/",
  "@type": "Person",
  "name": "Jane Doe",
  "jobTitle": "Professor",
  "telephone": "(425) 123-4567",
  "url": "http://www.janedoe.com"
}
```

### Expanded

Where:

* No @context is given so all URLs are written out in full.
* http://schema.org is labelled as an @id since we are now not getting this information from the @context fetched from http://schema.org
* @value is used to explicitly specify the value (this is usually used where other information needs to be included, such as @type of the property.
```
[
  {
    "@type": [
      "http://schema.org/Person"
    ],
    "http://schema.org/jobTitle": [
      {
        "@value": "Professor"
      }
    ],
    "http://schema.org/name": [
      {
        "@value": "Jane Doe"
      }
    ],
    "http://schema.org/telephone": [
      {
        "@value": "(425) 123-4567"
      }
    ],
    "http://schema.org/url": [
      {
        "@id": "http://www.janedoe.com"
      }
    ]
  }
]
```

### Flattened

Where the data is placed explicitly in a @graph that one can make statements about (here just with an explicit ID)

```
{
  "@context": "http://schema.org/",
  "@graph": [
    {
      "id": "_:b0",
      "type": "Person",
      "jobTitle": "Professor",
      "name": "Jane Doe",
      "telephone": "(425) 123-4567",
      "url": "http://www.janedoe.com"
    }
  ]
}
```

### Framed

This describes how a graph of nodes can actually have many different tree structures (these are apparently often expected by JSON programmers).  See the [JSON-LD Framing Spec](https://json-ld.org/spec/latest/json-ld-framing/) for examples.

## Other

Although Bioschemas only explicitly supports JSON-LD, there might be older formats used on certain sites that could be converted to JSON-LD.  We probably won't require parsers to support this, though they can if they choose.

