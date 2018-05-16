## rest::server
A HTTP server and root router.

#### *Synopsis*
Defined in header <[rest/server.hpp](https://github.com/talybin/rest/blob/master/rest/server.hpp)>
```cpp
struct server : router
```
#### *Member Functions*
Inherit all public member functions of [rest::router](https://github.com/talybin/rest/wiki/rest::router) with additional server based functions below

| Name | Description |
| ---- | ----------- |
| server | Constructor. Construct a server. |
| listen | Binds and listens for connections. |

#### *Description*
Asynchronous server listens for HTTP requests and process them using internal router as starting point.