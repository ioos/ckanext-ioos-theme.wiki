# Manual Service Monitor Update

This applies to the development service-monitor stack. 

At the docker-compose root:

```
sudo docker-compose run service-monitor /sbin/my_init -- /bin/bash
```

Once the initialization is complete.

### Reindex Services

```
python manage.py queue_reindex
```

### Queue Full Harvest

```
python manage.py queue_harvests
```

### Queue Provider Harvest

```
python manage.py queue_provider_harvest <PROVIDER>
```

