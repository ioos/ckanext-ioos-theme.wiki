### Show All Sources

```
$CKAN_HOME/bin/paster --plugin=ckanext-harvest harvester sources -c $CKAN_CONFIG/ckan.ini
```

### Clear Source

```
$CKAN_HOME/bin/paster --plugin=ckanext-harvest harvester -c $CKAN_CONFIG/ckan.ini rmsource <sourceid>
```