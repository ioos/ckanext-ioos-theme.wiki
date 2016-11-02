## CKAN API for Harvesting


### Create a new harvest job

```
curl -XPOST -d '{"source_id": "7045f125-6b59-4a1a-ae6f-bda8e2e47904"}' -H 'Content-Type: application/json' -H 'Authorization: <api-key>' "http://<ckan_host>/api/3/action/harvest_job_create"
```

### Harvest Show

```
curl -XGET "http://<ckan_host>/api/3/action/harvest_source_show?id=cencoos-waf" -s
```


### References

- [Harvest View Source Code](https://github.com/ckan/ckanext-harvest/blob/master/ckanext/harvest/controllers/view.py)
- [Harvest Actions](https://github.com/ckan/ckanext-harvest/blob/57173ff9fe6cf5a909d156d1c02c41442f9398b8/ckanext/harvest/logic/action/get.py)