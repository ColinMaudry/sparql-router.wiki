SPARQL router is an API engine that lets you share the results of SPARQL queries with a simple URL.

If you need assistance, feel free to email me at colin@maudry.com or ping me on Twitter at [@CMaudry](https://twitter.com/CMaudry).

### Create and update canned queries

![Create a query](https://www.lucidchart.com/publicSegments/view/0ea72916-0669-4b70-b388-dae7973c51b6/image.png)

`PUT` the query (see picture above) to `[app URL]/api/tables/[query name]`, `[app URL]/api/graphs/[query name]` or `[app URL]/api/ask/[query name]` depending on the query type, respectively `SELECT` queries on `/api/tables/`, `DESCRIBE` and `CONSTRUCT` queries on `/api/graphs/` and `ASK` queries on `/api/ask/`.

You can send the query either as a JSON object or as URL-endocoded parameters. See the details, especially the payload, in the [API documentation](https://sparql-router.herokuapp.com/api).

If authentication is enabled, you must specify the master credentials, configured in [the app configuration](https://github.com/ColinMaudry/sparql-router#configuration), with [basic authentication](https://en.wikipedia.org/wiki/Basic_access_authentication).

When you create or update a query, the server returns the URL of the resulting canned query in the first line of the response.

You can update a query either by `PUT`ing the query again.

### Get query results from a canned query

![Get query results](https://www.lucidchart.com/publicSegments/view/7a81dea2-5876-49b1-b6fe-4d9771da152a/image.png)

Do an HTTP GET to the query URL or open it in your Internet browser. A query URL looks like `http://yourhost.net/api/tables/biggest-asian-cities`. No authentication is required.

The response is the query results, in the default format (content-type) configured in the app configuration (`app.defaultAccept.{queryType}`).

You can request a specific format either:

- by specifying a content type in the `Accept` HTTP request header
- by adding a file extension to the query URL (http://yourhost.net/api/tables/biggest-asian-cities.csv)

See the possible extensions and content types per query type here. Certain SPARQL endpoints may not offer certain output formats.

#### Populating variables in the query

In order to make your queries more flexible and reusable, you can replace variables of the canned query with values passed via URL parameters.

Assume you saved the following query `which-organisation`:

```sparql
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

select ?personName ?organisation where {
    ?person foaf:name ?personName ;
            <uri:worksFor> ?organisation .
}
```

You can populate the value of `?personName` and adapt the query by passing the value as a URL parameter (note how special characters are escaped or URL-encoded):

```bash
curl "http://yourhost.net/api/tables/which-organisation?\$personName=%22John Frusciante%22"
```

Or as a JSON object:

```bash
curl -X POST http://yourhost.net/api/tables/which-organisation --data '{"$personName"="\"John Frusciante\""}' -H "Content-Type: application/json"
```

### Do a passthrough (one-shot) query

![One shot](https://www.lucidchart.com/publicSegments/view/cff1a6f9-7c31-475c-8249-ebab6983f4f3/image.png)

You may want to query a SPARQL endpoint without saving the query. You can do so by:

- Doing an HTTP GET on `/sparql` and specifying the `query` path parameter, with the URL-encoded query. Example:

```bash
curl http://yourhost.net/sparql?query=select%20*%20where%20%7B%3Fs%20%3Fp%20%3Fo%7D%20limit%201

#for this query: select * where {?s ?p ?o} limit 1
```

You can URL-encode any string with the [dencoder](http://meyerweb.com/eric/tools/dencoder/) Web app.

- Doing an HTTP POST on `/sparql` and specifying the query in a JSON object:

```bash
curl -X POST http://yourhost.net/sparql --data '{"query" : "select * where {?s ?p ?o} limit 1"}'
```

If you don't want to query the default endpoint, you can pass an `endpoint` parameter (URL or JSON) with the URL of the endpoint you want to query.

The response is the query results, in the default format (content-type) configured in the app configuration (`app.defaultAccept.{queryType}`).

You can request a specific format by specifying a content type in the `Accept` HTTP request header.

One-shot queries are performed by doing an HTTP GET on the endpoint, passing the query in a `query` parameter. If the endpoint expects another parameter name for SPARQL Update queries (such as `update`), SPARQL Update queries will not work.
