
SPARQL router is an API engine that lets you share the results of SPARQL queries with a simple URL.

## Short version

1. Set up the SPARQL endpoint your queries will hit in the app configuration
1. Create (`POST`) the query you want to expose, giving it a meaningful name (Example: /tables/most-populated-cities-in-africa). You can also simply create an `.rq` file in `/public/tables` or `/public/graphs` directories.
1. Share the URL, with the optional possibility to specify the format of the results (Example: /tables/most-populated-cities-in-africa**.csv**)
1. Every time someone `GET` this URL, the query is run against the configured endpoint and returns the results

## Long version

### Configure

[Here](https://github.com/ColinMaudry/sparql-router#configuration)

### Create and update queries

There are two ways to create queries:

1) Create a file in `[app folder]/public/tables`, `[app folder]/public/graphs` or `[app folder]/public/update` that contains the SPARQL query.

2) `POST` the query to `[app URL]/tables`, `[app URL]/public/graphs` or `[app URL]/public/update` depending on the query type, respectively `SELECT` queries on `/tables` and `DESCRIBE` and `CONSTRUCT` queries on `/graphs`. You must specify the master credentials, configured in [the app configuration](https://github.com/ColinMaudry/sparql-router#configuration), with [basic authentication](https://en.wikipedia.org/wiki/Basic_access_authentication).

When you create or update a query, the server returns the URL of the resulting canned query in the first line of the response.

You can update a query either by `POST`ing the query again, or by editing the corresponding query file.

### Get query results from a canned query

Do an HTTP GET to the query URL or open it in your Internet browser. A query URL looks like `http:/yourhost.net/tables/biggest-asian-cities`. No authentication is required.

### Do a one-shot query

You may want to query the SPARQL endpoint without saving the query. You can do so by:

The response is the query results, in the default format (content-type) configured in the app configuration (`app.defaultAccept.{queryType}`).

You can request a specific format either:

- by specifying a content type in the `Accept` HTTP request header
- by adding a file extension to the query URL (http:/yourhost.net/tables/biggest-asian-cities**.csv**)

