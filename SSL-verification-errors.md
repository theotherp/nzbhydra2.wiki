In some cases you may encounter errors when Hydra tries to communicate with an indexer and throws an `unrecognized_name` error. You can add the indexer's hostname under the "Disable SNI" option in the main config section.

It's recommended to keep your Java version updated. Not only because of security updates but also because newer versions may contain updates regarding SSL certificates without Hydra may not be able to access indexers.

An option to ignore verification errors only for certain hosts without having to disable SSL verification completely is in the works.