In interfaces such as `server.addRoute()`，`server.Get()`,`server.Post()`,`server.Put()`,`server.Delete()`, we need to describe the pattern of the url requested by the user to match the corresponding handler and execute it.

We can declare a static URL pattern, which requires that the requested URL match exactly with the URL we declare to match successfully. The following are examples of static url patters:
``` 
/hello/world/
```
For the above url mode, only `/hello/world/` or `/hello/world` will match successfully.
```
/a/static/url/pattern
```

In `server.addRoute()` or `server.Get|Post|Put|Delete()` interface,