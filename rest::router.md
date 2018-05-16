A complete middleware and routing system.

#### *Synopsis*
Defined in header <[rest/router.hpp](https://github.com/talybin/rest/blob/master/rest/router.hpp)>
```cpp
struct router
```
#### *Member Functions*

| Name | Description |
| ---- | ----------- |
| router | Constructor. Construct a router. |
| use  | Mounts the specified middleware function at the specified path: the middleware function is executed when the **base** of the requested path matches path. |
| all  | This method matches all supported HTTP verbs (GET, PUT, POST, DELETE). This differ from use() method by matching specified uri path completely. |
| get  | Routes HTTP GET requests to the specified path with the specified callback function. |
| put  | Routes HTTP PUT requests to the specified path with the specified callback function. |
| post | Routes HTTP POST requests to the specified path with the specified callback function. |
| del  | Routes HTTP DELETE requests to the specified path with the specified callback function. |
| param | Register handler to be called when matched path contains named parameter. |

#### *Description*
A router object is an isolated instance of middleware and routes. You can think of it as a “mini-application,” capable only of performing middleware and routing functions. Every [rest::server](https://github.com/talybin/rest/wiki/rest::server) has a built-in router.
A router behaves like middleware itself, so you can use it as an argument to rest::server::use() or as the argument to another router’s use() method.