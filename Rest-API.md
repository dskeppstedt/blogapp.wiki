
# API

## Posts - Resource for a blog post

### **GET** `/api/1/posts/`

List the posts resource. 
By default **100 posts** are returned.

Example response:
```
{
  "data": [
    {
      "id": 1,
      "title": "Hello",
      "Body": "What ",
      "author": "Jane Doe",
      "created_at": "2016-01-05T22:58:07.546469Z",
      "updated_at": "2016-01-05T22:58:07.546469Z"
    },
    {
      "id": 34,
      "title": "World",
      "Body": "World is not enough",
      "author": "Joe Doe",
      "created_at": "2016-01-06T12:42:16.647475Z",
      "updated_at": "2016-01-06T12:42:16.647475Z"
    }
  ]
}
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







