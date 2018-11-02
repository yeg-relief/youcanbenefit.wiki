# elasticsearch
* [installation tutorial](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-elasticsearch-on-ubuntu-16-04)


![elasticsearch model](https://github.com/yeg-relief/design/blob/master/pictures/Elasticsearch-model.png?raw=true)

# screener AKA master-screener, master_screener
* this is the serialized form that is given to the user. Collects data that will be used to with a [percolator query](https://www.elastic.co/guide/en/elasticsearch/reference/5.4/query-dsl-percolate-query.html).
* it is made in the ["FormBuilder"](https://github.com/yeg-relief/screenerClient/tree/master/src/app/admin/screener) at the `admin/screener/edit` client route.
* it is served in the  `/api/screener` route in the `api-server`.
* it cached in memory in the [`screenerCache`](https://github.com/yeg-relief/api-server/blob/master/app/cache/screener-cache.ts)
* [`GET http://localhost:9200/questions/screener/_search?pretty=true`](http://localhost:9200/questions/screener/_search?pretty=true) will return you the last `25` screeeners
* [`GET http://localhost:9200/questions/screener/_mapping?pretty=true`](http://localhost:9200/questions/screener/_mapping?pretty=true) will return the mapping for the screener

# queries
* these contain a [bool query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-bool-query.html) in the `query` property. They also have a `meta` object property that holds `program_guid` and `id`
this is the `query id` and the `program id` the query is associated with.
* is is used in the [NotificationEngine](https://github.com/yeg-relief/api-server/blob/master/app/notification-engine/notification-engine.ts).
* the `NotificationEngine` is accessed in the `api/notification/` takes form data.
* the form data is sent from the `/master-screener/questions` client route. Found in the `master-screener` module on the client side.
* the conditions making up the bool query are input in the `admin/programs/application-edit/:guid` section of the client app. There is an [[application data model|Application-data-model]] generated client side this is translated to the `elasticsearch` data model in the [query-converter.ts](https://github.com/yeg-relief/api-server/blob/master/app/notification-engine/query-converter.ts).
* [GET `http://localhost:9200/master_screener/queries/_search?pretty=true`](http://localhost:9200/master_screener/queries/_search?pretty=true) will return you `25` queries.
* [GET `http://localhost:9200/master_screener/queries/_mapping?pretty=true`](http://localhost:9200/master_screener/queries/_mapping?pretty=true) will return the query mappings.

# user_facing
* these are the programs that the user is searching for. 
* this is the `user_facing` information. The `application_facing` information is the collection of queries.
* the [program_cache](https://github.com/yeg-relief/api-server/blob/master/app/cache/program-cache.ts) holds these in an `in-memory cache` in the server.
* they are constructed in the [program edit section in the admin client](http:4200/admin/programs/edit/new)
* [GET `http://localhost:9200/programs/user_facing/_search?pretty=true`](http://localhost:9200/programs/user_facing/_search?pretty=true) will return you `25` user_facing.
* [GET `http://localhost:9200/programs/user_facing/_mapping?pretty=true`](http://localhost:9200/programs/user_facing/_mapping?pretty=true) will return the user_facing mappings.