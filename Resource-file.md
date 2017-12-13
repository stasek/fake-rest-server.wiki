The server needs a resource file. The resource file is called the resource.json by default and is located in the project's resources directory.

If the server does not find this file, the default file will be installed.
In the logs you will see:
```log
2017-12-12 21:29:47 INFO  ResourceList - [
  {
    "resource": "/",
    "path": "/error.json",
    "You must do resource.json and put in resource folder your project":""
  }
]
```
If you use a Kotlin, you do not need to specify a resource file. The server will try to find "/resource.json" in resources directory.

```kotlin
//start in default port 7000, default resource file
FakeServer().server() 
//start in port 8080, resource file /fake/res.json in resources directory your project.
FakeServer(port : Int = 8080,pathToFileContainsResource: String = "/fake/res.json")
          .server()
```

If you use Java, you must specify the port and the path to the resource file.

```java
FakeServer(8080,String "/fake/res.json").server();
```
### Minimal contents of a file
```json
[
  {
    "resource": "/api/hello/",
    "path": "/hello.json"
  }
]
```
on the get request `http://ip:port/api/hello` server will respond to the contents of the file "hello.json".
status code 200, content-type json.