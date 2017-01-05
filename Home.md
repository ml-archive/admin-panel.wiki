The authed backend user is published to each view by the request storage

in leaf
```
#(request.storage.authedBackendUser.name)"
````
in swift
```
request.storage["authedBackendUser"] as? BackendUser
```