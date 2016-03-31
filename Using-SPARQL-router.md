
SPARQL router is an API engine that lets you share the results of SPARQL queries with a simple URL.

## Short version

1. Set up the SPARQL endpoint your queries will hit in the app settings
1. Create (`POST`) the query you want to expose, giving it a meaningful name (Example: /tables/most-populated-cities-in-africa). You can also simply create an `.rq` file in `/public/tables` or `/public/graphs` directories.
1. Share the URL, with the optional possibility to specify the format of the results (Example: /tables/most-populated-cities-in-africa**.csv**)
1. Every time someone `GET` this URL, the query is run against the configured endpoint and returns the results

## Long version

### Configure

[Here](https://github.com/ColinMaudry/sparql-router#configuration)

### Create and update queries

There are two ways to create queries:

1) Create a file in `[app folder]/public/tables`, `[app folder]/public/graphs` or `[app folder]/public/update` that contains the SPARQL query.

2) `POST` the query to `[app URL]/tables`, `[app URL]/public/graphs` or `[app URL]/public/update` depending on the query type, respectively `SELECT` queries on `/tables` and `DESCRIBE` and `CONSTRUCT` queries on `/graphs`. You must specify the master credentials, configured in [the app settings](https://github.com/ColinMaudry/sparql-router#configuration), with [basic authentication](https://en.wikipedia.org/wiki/Basic_access_authentication).

You can update a query either by `POST`ing the query again, or by editing the corresponding query file.

