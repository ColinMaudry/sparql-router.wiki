SPARQL router is an API engine that lets you share the results of SPARQL queries with a simple URL.

If you need assistance, feel free to email me at colin@maudry.com or ping me on Twitter at [@CMaudry](https://twitter.com/CMaudry).

### Create and update canned queries

![Create a query](https://www.lucidchart.com/publicSegments/view/0ea72916-0669-4b70-b388-dae7973c51b6/image.png)

There are two ways to create queries:

1) Create a file in `[app folder]/public/tables`, `[app folder]/public/graphs` or `[app folder]/public/update` that contains the SPARQL query.

2) `POST` the query (see picture above) to `[app URL]/tables/[query name]`, `[app URL]/public/graphs/[query name]` or `[app URL]/public/update/[query name]` depending on the query type, respectively `SELECT` queries on `/tables` and `DESCRIBE` and `CONSTRUCT` queries on `/graphs`. You must specify the master credentials, configured in [the app configuration](https://github.com/ColinMaudry/sparql-router#configuration), with [basic authentication](https://en.wikipedia.org/wiki/Basic_access_authentication).

When you create or update a query, the server returns the URL of the resulting canned query in the first line of the response.

You can update a query either by `POST`ing the query again, or by editing the corresponding query file.

### Get query results from a canned query

![Get query results](https://www.lucidchart.com/publicSegments/view/7a81dea2-5876-49b1-b6fe-4d9771da152a/image.png)

Do an HTTP GET to the query URL or open it in your Internet browser. A query URL looks like `http://yourhost.net/tables/biggest-asian-cities`. No authentication is required.

The response is the query results, in the default format (content-type) configured in the app configuration (`app.defaultAccept.{queryType}`).

You can request a specific format either:

- by specifying a content type in the `Accept` HTTP request header
- by adding a file extension to the query URL (http://yourhost.net/tables/biggest-asian-cities.csv)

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

You can populate the value of `?personName` and adapt the query by passing the value:

```bash
curl http://yourhost.net/tables/which-organisation?$personName="John Frusciante"
```

### View a query

Queries created via `POST` are saved with the `.rq` extension, unless you created the file by hand:

```bash
curl http://yourhost.net/graphs/query-name.rq
```

### Do a one-shot query

![One shot](https://www.lucidchart.com/publicSegments/view/cff1a6f9-7c31-475c-8249-ebab6983f4f3/image.png)

You may want to query the SPARQL endpoint without saving the query. You can do so by:

- Doing an HTTP GET on `/sparql` and specifying the `query` path parameter, with the URL-encoded query. Example:

```
curl http://yourhost.net/sparql?query=select%20*%20where%20%7B%3Fs%20%3Fp%20%3Fo%7D%20limit%201

#for this query: select * where {?s ?p ?o} limit 1
```

You can URL-encode any string with the [dencoder](http://meyerweb.com/eric/tools/dencoder/) Web app.

- Doing an HTTP POST on `/sparql` and specifying the query in the body of the request.

```
curl -X POST http://yourhost.net/sparql -d "select * where {?s ?p ?o} limit 1"
```

The response is the query results, in the default format (content-type) configured in the app configuration (`app.defaultAccept.{queryType}`).

You can request a specific format by specifying a content type in the `Accept` HTTP request header.

One-shot queries use the configuration for table and graph queries (SELECT, DESCRIBE and CONSTRUCT), thus SPARQL Update queries may not work.