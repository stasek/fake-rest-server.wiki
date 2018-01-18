You can use a filter by id for an array of objects.

```json
[
  {
    "id":   12,
    "name": "Bender",
    "last_name": "Rodriguez",
    "age": "22"
  },
  {
    "id": 51,
    "name": "Maria",
    "last_name": "Rodriguez",
    "age": "23"
  }
]
```
resource file
```json
...  
{
    "resource": "/api/robot/*/",
    "code": 200,
    "path": "/robot.json",
    "method": ["get"]
  }
...
```
if server/api/robot/12/ answer first structure
if server/api/robot/51/ answer second structure