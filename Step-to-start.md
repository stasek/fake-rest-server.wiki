1. **add dependency** for you project https://bintray.com/stasek/maven/fake-rest-server

2. **create resource file** [[Resource file]] and content files [[Simple request]]

3. **create FakeServer**

   kotlin
```kotlin
var app = FakeServer()
```

   java
```java
FakeServer app = new FakeServer()
```

4. **start**

```
app.server()
```
   Fake server is available http://localhost:7000


   If you want ip this machine use ```List<String> thisInetAddresses()```. Return list this machine ip without loop address.

5. **stop**

```
app.stop()
```