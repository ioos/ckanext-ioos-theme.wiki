Occasionally the Solr search index contents can become out of sync with CKAN database. This can occur if the database is restored to a prior version, or if the spatial search backend is changed in the CKAN configuration, among other causes.  Remedying the situation involves rebuilding the search index via `paster` via the `search-index rebuild` command.  There are two main forms to the command:

`paster --plugin=ckan search-index rebuild -c /etc/ckan/default/ckan.ini` will first clear the index contents and then rebuild the index.

`paster --plugin=ckan search-index rebuild -r -c /etc/ckan/default/ckan.ini` will keep the original index intact and
will incrementally update the documents contained within the index.  This appears to run slower than the previous invocation, but has the advantage that it keeps the documents intact while running, so it is preferable when performing operations on a production deployment.



## Example usage:
Log into the server that's running the docker container.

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