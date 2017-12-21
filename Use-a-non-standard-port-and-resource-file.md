Use the constructor to specify the port and the resource file.

**kotlin**
```kotlin
val app = FakeServer(80)                                // specify port
val app = FakeServer(8080, "/fs/res.json")              // specify port and resource file
val app = FakeServer(resourceFilePath = "/fs/res.json") // specify resource file
```
**java**
```java

FakeServer app = new FakeServer(8080, "/fs/res.json")   // specify port and resource file
```