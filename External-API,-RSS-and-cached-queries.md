## API reference
Every endpoint, parameter and response is documented in the Swagger UI. Open `<yourFullUrl>/swagger-ui/index.html` in your own instance (e.g. `http://127.0.0.1:5076/swagger-ui/index.html`)

Use the selector at the top right to switch between the two definitions:

* **newznab**: the Newznab/Torznab API under `/api`, `/rss` and `/torznab/api` that Sonarr, Radarr, NZB clients etc. use. It also lists the older stats and history endpoints under `/api/stats` and `/api/history`.
* **externalapi**: the API for scripts and dashboards under `/externalapi/v1`: statistics, search, download and notification history, the current log file and backups. Use it instead of `/api/stats` and `/api/history` for anything new.

This page only covers what the Swagger UI doesn't describe.

## Newznab API extensions
The API under `/api` follows the [Newznab specification](https://newznab.readthedocs.io/en/latest/misc/api/). Hydra adds a few parameters to it:

* `indexers`: a comma separated list of the names of the indexers to search. Without it Hydra searches all indexers enabled for API searches.
* `cachetime`: see [Caching](#caching).

Hydra always returns all available Newznab attributes, so it ignores the `extended` parameter.

## Caching
You can cache any query for some time. Add the `cachetime` parameter to the query; its value is the number of minutes the result stays cached. Example:

`http://127.0.0.1:5076/api?apikey=myapikey&t=tvsearch&cachetime=60` searches for new TV show releases. If the very same query ran in the last 60 minutes, Hydra returns the cached results without querying your indexers. Once the cached results are older than 60 minutes, Hydra queries your indexers again and caches the new results.

The cache key is made of all other API parameters, so only a query with exactly the same parameters is served from the cache. If you add a category to the URL above (`http://127.0.0.1:5076/api?apikey=myapikey&t=tvsearch&cachetime=60&cat=5040`), Hydra runs the search again and stores it as a separate cache entry.

You can also set a global cache time in the config. Hydra uses it for every search, except API searches that pass their own `cachetime`.

## RSS
Newznab results are valid RSS, so any RSS reader or tool that reads RSS feeds (e.g. NZBGet) can use a search URL directly. The `/rss` endpoint exists too, but it does the same thing as `/api`.

## Older stats and history endpoints
The endpoints under `/api/stats` and `/api/history` only answer when "Allow stats access via API" is enabled in the authentication settings. Their request bodies are listed in the Swagger UI. You can replace the JSON in a request with dot notation: instead of `someJson={"a":123,"b":"foobar"}` (URL encoded) you can pass `someJson.a=123&someJson.b=foobar`.
