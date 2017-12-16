Contents of the resource file.
```json
[
  {
    "resource": "/api/hello/",
    "path": "/hello.json"
}
]
```
The minimum content of the resource description.
This means that the get request to the resource ip:port/api/hello/, will return the contents of the file hello.json.
Status code 200, Content-type application/json. In case of error status code 400, body _error.json_.

```json
[
{
    "resource": "/api/robots/",
    "code": 200,
    "path": "/robots.json",
    "method": ["get"],
    "path_to_error": "/forbidden.json",
    "error_code": 403,
    "required_headers": {
      "token": "123456789"
    }
  }
]
```
This get request to resource ip:port/api/robots/, will return the contents of the file robots.json.
In this request, the availability will be checked in headers _"token": "123456789"_. **Attention is case-insensitive**.
In case of error status code 403, body _forbidden.json_.

```json
[
{
    "resource": "/api/login/",
    "code": 200,
    "path": "/token.json",
    "method": ["put", "post"],
    "required_field": {
      "login": "admin",
      "password": "killall"
    }
]
```
This post and get requests to resource ip:port/api/login/, will return the contents of the file token.json.
In this request, the availability will be checked in field in body _"login": "admin", "password": "killall"_. **Attention is case-insensitive**.
In case of error status code 400, body _error.json_.

```json
[
{
    "resource": "/api/file/file.jpg",
    "code": 200,
    "path": "/file.jpg",
    "method": ["get"],
    "content_type": "binary"
  }
]
```
This post and get requests to resource ip:port/api/file/file.jpg, will return the contents of the file file.jpg.
Content-Type application/octet-stream.

```json
  {
    "resource": "/api/robots/",
    "code": 200,
    "path": "/robots.json",
    "method": ["get"],
    "path_to_error": "/empty.json",
    "error_code": 200,
    "required_headers": {
      "token": "123456789"
    },
    "required_queries": {
      "last_name": ["Rodriguez", "Fry"]
    }
  }
```
his get request to resource ip:port/api/robots/, will return the contents of the file robots.json.
In this request, the availability will be checked in headers _"token": "123456789"_ and queries _"last_name": ["Rodriguez", "Anna"]_. **Attention is case-insensitive**.
In case of error status code 200, body _empty.json_.
This checked queries for type ?last_name=Rodriguez&last_name=Fry.
If you are using a different type, add it as a single value to the array.
example: ?filter={"status": "open", "assignee": 123}
use 
```json
 "required_queries": {
      "filter": ["{"status": "open", "assignee": 123}"]
    }
```