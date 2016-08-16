## Pagination

The recommendation is to support use of both the HTTP Range header plus query string parameters, offset and limit.
Given support for both options, the query-string parameters should override the Range header. 
[http://www.restapitutorial.com/media/RESTful_Best_Practices-v1_1.pdf](http://www.restapitutorial.com/media/RESTful_Best_Practices-v1_1.pdf)

```
Range: items=25-49
```
or
```
?offset=0&limit=25
```
to return maximum of 25 items starting from 0.

The server response will include 
```
Content-Range: 25-49/66
```
where 25-49 is the items returned and 66 is the number of items available in the server.  It is also valid to replace the total items available (66 in this case) with an asterisk (“*”) if the number of items is unknown at response time, or if the calculation of that number is too expensive.  In this case the response header would look like this: 
```
Content-Range: items 40-65/* 
```
## Filtering
```
GET http://www.example.com/users?filter="name::todd|city::denver|title::grand poobah”
```
or [JSON API recommendation](http://jsonapi.org/recommendations/#filtering)
```
GET http://www.example.com/user?filter[name]=todd&filter[title]="grand poobah"
```

## Sorting
The recommended approach is to utilize a `sort` query-string parameter that contains a delimited set of property names.  Behavior is, for each property name, sort in ascending order, and for each property prefixed with a dash (“`-`”) sort in descending order.  Separate each property name with a vertical bar (“`|`”), which is consistent with the separation of the name/value pairs in filtering, above. For example, if we want to retrieve users in order of their last name (`ascending`), first name (`ascending`) and hire date (`descending`), the request might look like this: 

```
GET http://www.example.com/users?sort=last_name|first_name|-hire_date
```

## Asynchronous Processing

Consider a situation when you need to create a resource and the operation takes long time to complete.

```
POST /photos HTTP/1.1
```

The request SHOULD return a status `202 Accepted` with a link in the `Content-Location` header.

```
HTTP/1.1 202 Accepted
Content-Type: application/vnd.api+json
Content-Location: https://example.com/photos/queue-jobs/5234

{
  "data": {
    "type": "queue-jobs",
    "id": "5234",
    "attributes": {
      "status": "Pending request, waiting other process"
    },
    "links": {
      "self": "/photos/queue-jobs/5234"
    }
  }
}
```

To check the status of the job process, a client can send a request to the location given earlier.
```
GET /photos/queue-jobs/5234 HTTP/1.1
Accept: application/vnd.api+json
```

When job process is done, the request SHOULD return a status 303 See other with a link in Location header.
```
HTTP/1.1 303 See other
Content-Type: application/vnd.api+json
Location: https://example.com/photos/4577
```
