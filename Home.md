Welcome to the hasit wiki!

If your preferred response type is JSON, please pass a header with your request "Accept application/json".


## **GET** - Status of the subdomain `<subdomain>.hasitdev.online/api/status`


### 200 - Success

```
{
    "status" : "yes/no"
}
``` 

### 404 - Not Found

```
{
    "status" : "false",
    "message" : "Could not find subdomain."
}
``` 
  
  

***

## **PUT**- Update the status of the subdomain to yes `<subdomain>.hasitdev.online/api/status/update/yes`


### 200 - Success

```
{
    "status" : "yes"
}
``` 

### 404 - Not Found

```
{
    "status" : "false",
    "message" : "Could not find subdomain."
}
``` 

  
  

***

## **PUT**- Update the status of the subdomain to no `<subdomain>.hasitdev.online/api/status/update/no`


### 200 - Success

```
{
    "status" : "no"
}
``` 

### 404 - Not Found

```
{
    "status" : "false",
    "message" : "Could not find subdomain."
}
``` 


***

## **POST**- Create a subdomain with a given name. `hasitdev.online/api/subdomain`

Parameters
```
name : string
```


### 200 - Success

```
{
  "name": "nick",
  "yes_protected": false,
  "no_protected": false,
  "updated_at": "2016-12-26 06:26:45",
  "created_at": "2016-12-26 06:26:45",
  "id": 5,
  "status": {
    "is_yes": false,
    "subdomain_id": 5,
    "updated_at": "2016-12-26 06:26:45",
    "created_at": "2016-12-26 06:26:45",
    "id": 5
  }
}
``` 

### 400 - Bad Request

```
{
    "status" : "false",
    "message" : "Did not provide a valid name for the subdomain."
}
``` 

### 400 - Bad Request

```
{
    "status" : "false",
    "message" : "Subdomain already exists."
}
``` 