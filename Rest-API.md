
# API

## Posts - Resource for a blog post

### **GET** `/api/1/posts/`

List the posts resource. 
By default **100 posts** are returned.

Example response:
```
{
data:[
...
]
}
```

**Parameters:**
* count = number of posts returned. Default 100

**Successful response code:**
* 200: All is well.

**Error codes:**
* 500: Default server error. Something is broken.
* 400: Malformed request body. Something is wrong with supplied JSON.
* 406: Accept headers are not application/json


***







