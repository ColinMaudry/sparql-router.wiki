SPARQL router is an API engine that lets you share the results of SPARQL queries with a simple URL.

If you need assistance, feel free to email me at colin@maudry.com or ping me on Twitter at [@CMaudry](https://twitter.com/CMaudry).

### Configure

Make sure the application is [properly installed](https://github.com/ColinMaudry/sparql-router#installation).

The default configuration sits in `[app folder]/config/default.json`. Out-of-the-clone, the configuration queries the repository where I store [the data.gouv.fr (dgfr:) ontology](https://github.com/ColinMaudry/datagouvfr-rdf/blob/master/ontology/dgfr.ttl). This is also the data that I use for the tests (as configured in `[app folder]/config/test.json`).

The first thing to get started is consequently to make a copy of the default configuration template:

```bash
cp config/default-template.json config/default.json
```

#### The SPARQL endpoints

Two endpoints must be configured:

- `endpoints.system`: the endpoint where the canned query metadata is stored. This is also the endpoint where the system queries are stored when you run `npm run initialize`.
- `endpoints.default`: the endpoint that will be used for queries that don't have a specified endpoint URL.

Endpoint properties:

- `scheme`: whether the endpoint is reachable via http or https protocol.
- `hostname`: the address where the SPARQL endpoint is deployed. Example: `mydomain.com`
- `port`: the port number on which the SPARQL endpoint runs.
- `queryPath`: this is the path used to make the full endpoint URL.
If the endpoint is `http://mydomain.com/data/sparql`, `queryPath` must be `/data/sparql`.
- `queryParameterName`: When passing a custom query to a SPARQL endpoint, you must use a URL parameter (Example: `http://mydomain.com/data/sparql?query=select%20*%20where%20%7B%3Fs%20%3Fp%20%3Fo%7D%20limit%201`). It's usally `query`, but in case your endpoint uses a different parameter name, you can change it here.
- `headers`: an object in which you can add custom headers that will be sent with all SPARQL queries to the configured endpoint.

#### The application

You can disable authentication if you want to enable anyone to use your instance of SPARQL router (see [the actions that require authentication](#actions-that-require-authentication). If authentication is enabled, you should configure the user name and password (HTTP Basic authentication):

- `app.user`: the master user name
- `app.password`: the master password

Other properties:

- `app.defaultAccept`: when no `Accept` format is provided by the user request, these content types are requested by default
- `app.port`: the port on which the application runs
- `app.maxQueryLength`: the maximum number of characters allowed in a query


Although it's only necessary for the Swagger API documentation and to have helpful feedback when creating a query, you should configure the public facing URL (the URL your users hit to use the API):

- `app.public.scheme`: whether the API is reachable via http or https protocol.
- `app.public.hostname`: the domain where the API is deployed.
- `app.public.port`: the port through which the API is reachable. If it's 80 (http) or 443 (https) you can leave it empty.


#### Add the system queries to the system endpoint

Certain actions performed by the SPARQL router require SPARQL queries, such as the creation of a new query. These queries use the same mechanisms as the queries created by users. In order to add or update the system queries and make the SPARQL router ready, run:

```bash
npm run initialize
```
This command must be run:

- when you deploy SPARQL router for the first time
- when you upgrade SPARQL router to a newer version