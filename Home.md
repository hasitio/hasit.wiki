Welcome to the hasit wiki!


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

## **PUT **- Update the status of the subdomain to yes `<subdomain>.hasitdev.online/api/status/update/yes`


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

## **PUT **- Update the status of the subdomain to no `<subdomain>.hasitdev.online/api/status/update/no`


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