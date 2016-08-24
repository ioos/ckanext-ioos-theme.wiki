Occasionally the search index gets out of sync with what's in the database. I'm not entirely sure how or why this is but the remedy involves running a command to rebuild the index.

Log into the server that's running the docker container

```
docker exec -it ckan /bin/bash

root@somehash:/# $CKAN_HOME/bin/paster --plugin=ckan search-index rebuild -c /etc/ckan/default/ckan.ini
2016-08-24 15:45:32,882 DEBUG [ckanext.spatial.plugin] Setting up the spatial model
2016-08-24 15:45:32,967 DEBUG [ckanext.spatial.model.package_extent] Spatial tables defined in memory
2016-08-24 15:45:32,982 DEBUG [ckanext.spatial.model.package_extent] Spatial tables already exist
2016-08-24 15:45:33,018 DEBUG [ckanext.harvest.model] Harvest tables defined in memory
2016-08-24 15:45:33,023 DEBUG [ckanext.harvest.model] Harvest tables already exist
2016-08-24 15:45:33,110 INFO  [ckan.lib.search] Rebuilding search index...
2016-08-24 15:45:33,112 INFO  [ckan.lib.search] Rebuilding the whole index...
Indexing dataset 11/112016-08-24 15:45:33,822 INFO  [ckan.lib.search] Finished rebuilding search index.
2016-08-24 15:45:33,859 INFO  [ckan.lib.search] Commited pending changes on the search index
```