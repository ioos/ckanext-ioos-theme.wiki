## CKAN API for Harvesting


### Create a new harvest job

```
curl -XPOST -d '{"source_id": "7045f125-6b59-4a1a-ae6f-bda8e2e47904"}' -H 'Content-Type: application/json' -H 'Authorization: <api-key>' "http://<ckan_host>/api/3/action/harvest_job_create"
```

### Harvest Show

```
curl -XGET "http://192.168.99.100:8080/api/3/action/harvest_source_show?id=cencoos-waf" -s
```



