
SPARQL router is an API engine that lets you share the results of SPARQL queries with a simple URL.

## Short version

1. Set up the SPARQL endpoint your queries will hit in the app configuration
1. Create (`POST`) the query you want to expose, giving it a meaningful name (Example: /tables/most-populated-cities-in-africa). You can also simply create an `.rq` file in `/public/tables` or `/public/graphs` directories.
1. Share the URL, with the optional possibility to specify the format of the results (Example: /tables/most-populated-cities-in-africa**.csv**)
1. Every time someone `GET` this URL, the query is run against the configured endpoint and returns the results

## Long version

### Configure

The default configuration sits in `[app folder]/config/default.json`. The default configuration queries the repository where I store [the data.gouv.fr (dgfr:) ontology](https://github.com/ColinMaudry/datagouvfr-rdf/blob/master/ontology/dgfr.ttl). This is also the data that I use for the tests.

[Certain actions](#actions-that-require-authentication) must be authenticated using the master user name and password:

- `app.user`: the master user name
- `app.password`: the master password

The endpoint configuration, where you configure the default SPARQL endpoint to be used by the queries.

- `endpoint.scheme`: whether the endpoint is reachable via http or https protocol.
- `endpoint.hostname`: the address where the SPARQL endpoint is deployed. Example: `mydomain.com`
- `endpoint.port`: the port number on which the SPARQL endpoint runs. 
- `endpoint.queryPath`: this is the path used to make the full endpoint URL.
If the endpoint is `http://mydomain.com/data/sparql`, `queryPath` must be `/data/sparql`.
- `endpoint.queryParameterName`: When passing a custom query to a SPARQL endpoint, you must use a URL parameter (Example: `http://mydomain.com/data/sparql?query=select%20*%20where%20%7B%3Fs%20%3Fp%20%3Fo%7D%20limit%201`). It's usally `query`, but in case your endpoint uses a different parameter name, you can change it here. 
- `endpoint.headers`: an object in which you can add custom headers that will be sent with all SPARQL queries to the configured endpoint.
- `app.defaultAccept`: when no `Accept` format is provided by the user request, these content types are requested by default

Although it's only necessary for the API documentation and having helpful feedback when creating a query, you should configure the public facing URL (the URL your users hit to use the API):

- `app.public.scheme`: whether the API is reachable via http or https protocol.
- `app.public.hostname`: the domain where the API is deployed.
- `app.public.port`: the port through which the API is reachable. If it's 80 (http) or 443 (https) you can leave it empty.

### Create and update queries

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




