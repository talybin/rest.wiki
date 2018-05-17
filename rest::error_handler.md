Error handler middleware.

#### *Synopsis*
Defined in header <[rest/router.hpp](/talybin/rest/blob/master/rest/router.hpp)>
```cpp
using param_handler = callback<const request&, response&, next&, const boost::string_view&>;
```

#### *Description*
Each router may have one or more error handler that will be executed (in order provided) in case of any exception or by manually calling [[rest::next]] with an error. If current router (where exception occurred) does not have an error handler it will be routed to parent router.<br>
Registered by [[rest::router::use]].

#### *See also*
[[rest::callback]]<br>
[[rest::request]]<br>
[[rest::response]]<br>
[[rest::next]]
