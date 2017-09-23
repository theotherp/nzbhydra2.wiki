In some cases you may encounter errors when Hydra tries to communicate with an indexer and throws an `unrecognized_name` error. You can add the indexer's hostname under the "Disable SNI" option in the main config section.

An option to ignore verification errors only for certain hosts without having to disable SSL verification completely is in the works.