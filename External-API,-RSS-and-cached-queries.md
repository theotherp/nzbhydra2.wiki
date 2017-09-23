### External API
Hydra exposes an external API for NZB searches which is compatible with the [newznab specification](http://newznab.readthedocs.io/en/latest/misc/api/). Access it via `<yourFullUrl>/api`, e.g. `http://127.0.0.1:5076/api`.

Additional parameters are:
`minage`, `minsize`, `maxsize` and `cachetime` (see below).

Supported media IDs:
`tvdbid`, `rid`, `tvmazeid`, `imdbid` and `tmdbid`.

Supported search types:
`search`, `tvsearch`, `movie` and `book`.

Hydra returns all available newznab attributes by default. The value of the parameter `extended` is ignored.

### Caching
Every query can be cached for a configurable amount of time. Just add a parameter with the name of "cachetime" to the query. Its value determines how long this result will be cached for in minutes. Example:

`http://127.0.0.1:5076/api?apikey=myapikey&t=tvsearch&cachetime=60` will search for new TV show releases. If the very same query was executed in the last 60 minutes your indexers won't be queried but instead the cached results will be returned. When the cached query results are older than 60 minutes your indexers will be queried and the new results are stored in the cache.

They cache key consists of any other API parameter, i.e. only queries with exactly the same parameters will be matched. If you added a category to the URL above (`http://127.0.0.1:5076/api?apikey=myapikey&t=tvsearch&cachetime=60&cat=5040`) it would be executed without and stored as a different cache entry.

### RSS
As the newznab spec follows RSS standards any search result should be readable from an RSS reader or any tool supporting RSS feeds (e.g. NZBGet). If you want you can use the endpoint `/rss` but it's effectively the same as `/api`.