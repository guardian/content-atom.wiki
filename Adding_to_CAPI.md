[ Note: Writing up some notes about how to add a new atom type to CAPI, based on
my experiences with the CTA atom. ]

## Introduction

CAPI is really a network of interoperating applications. For full details of the
names and roles of these applications, checkout the READMEs in the content-api
repo. For the purposes of Content Atoms we can safely limit ourselves to three:

  + ElasticSearch: the underlying data store that is used to index the CAPI
    content, including, of course, content-atoms.

  + Porter: is responsible for reading content atom events from a Kinesis
    stream, parsing them, and inserting the data into elasticsearch.

  + Concierge: implements the actual API by listening to the relavent endpoints
    and return data from ElasticSearch as structured data (e.g. JSON) to the
    client

We need to modify each of these in order to properly support our new atom type.
In many cases, the change is as trivial as adding your type to a list of
recognised or 'accepted' atoms. In other cases you might actually need to do
some special processing in order to allow your atom to function correctly.

As a general note, the CAPI team's preference is to have separate PRs for each
of the different CAPI components, so that they can be reviewed and merged
independantly. For the most part this works well enough for content atoms, as it
shouldn't cause problems to have, for example, Porter able to index your content
atom type, before Concerige is actually able to serve it (unknown atom types are
just excluded from the returned list).

In this document we will list the changes that you will need to make to each
CAPI component to support your new content atom.

### Elastic Search

### Porter

### Concierge
