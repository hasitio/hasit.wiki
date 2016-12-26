Welcome to the hasit wiki!


## GET - Status of the subdomain

<subdomain>.hasitdev.online/api/status

### 200 - Success
          body
```
{
    "status" : "yes/no"
}
``` 

### 404 - If sub-domain doesn't exist.

```
{
    "status" : "false",
    "message" : "Could not find subdomain."
}
``` 