## Queries and Co.
Manage script allow you to test cypher query and controllers responses.

## view api response
```
> node ./scripts/manage.js --task=api --path="/api/resource/4472/related/resource?limit=2&with=56415" --part=body
```

## test task
use the name options to set a specific task function to be loaded
```
> node ./scripts/manage.js --task=one-shot --name=''
```