### General
Hydra allows searching torrent search engines via the torznab protocol. For this you can install [Jackett](https://github.com/Jackett/Jackett) or [Cardigann](https://github.com/cardigann/cardigann). Add your torrent search engines there and then add Jackett/Cardigann to Hydra as an indexer.

### Torrent black hole
Hydra does not support downloaders for torrents, mainly because there are so many of them. Instead you can define a black hole folder in the "Downloading" section of the config. An icon will be displayed for torrent results. Clicking the icon will trigger the download of the torrent in the defined folder. Configure your torrent downloader to import torrents from that folder.

### Torznab endpoint
Hydra will not select any torznab indexers for default external API requests. External tools using the regular API endpoint cannot handle torznab results.

But there's a specific endpoint for torznab: `/torznab`. If you have multiple torznab engines you can add them to Hydra and then add Hydra to any tool that supports torznab using the URL `<yourUrl>/torznab`. Everything described in [External API, RSS and cached queries](https://github.com/theotherp/nzbhydra2/wiki/External-API,-RSS-and-cached-queries) applies here as well.

**Note**: A bug may cause duplicate torznab results (over time). See [#6](https://github.com/theotherp/nzbhydra2/issues/6)