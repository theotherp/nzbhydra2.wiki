The **downloaderScripts** folder contains scripts for NZBGet and sabnzbd. You can use them to report the success or failure of the actual content download for an NZB back to NZBHydra. The status will be displayed in the download history and to calculate a statistic of how high the percentage of successful downloads for a given indexer is.

### Note: This will soon not be necessary anymore. Hydra will pull the download state from the configured downloader.

## NZBGet
Add the one script to the scripts folder, reload NZBGet and configure the script with with the appropriate address and API key. Enable the script for all categories whre Hydra or any other tool using Hydra might send NZBs.

## sabnzbd
Edit the two files and add the appropriate address and API key. Copy them to the sabnzbd scripts folder. The file names should be self explanatory. Enable the script for all categories whre Hydra or any other tool using Hydra might send NZBs.