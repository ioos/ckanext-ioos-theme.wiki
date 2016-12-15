You have to login to the docker instance and get to a shell. Once in a shell, you can execute:

```
$CKAN_HOME/bin/paster --plugin=ckan sysadmin add username -c $CKAN_CONFIG/ckan.ini
```

where `username` is the account username.