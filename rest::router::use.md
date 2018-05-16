Mounts the specified middleware function at the specified path: the middleware function is executed when the base of the requested path matches path.

#### *Synopsis*
```cpp
void use(error_handler&& handler) noexcept;
void use(route_handler&& handler) noexcept;
void use(boost::string_view path, route_handler&& handler) noexcept;
```

#### *Description*
Register an error handler or a route handler with specified path. In first two overloads, where path argument is not present, default path is `/`. On processing HTTP request the path matches only on the base of uri, e.g. if current router's path **starts with** path specified as argument in use() method (or using default one).

#### *See also*
[[rest::error_handler]]<br>
[[rest::route_handler]]
