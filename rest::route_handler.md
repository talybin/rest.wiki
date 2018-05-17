Route handler middleware.

#### *Synopsis*
Defined in header <[rest/router.hpp](/talybin/rest/blob/master/rest/router.hpp)>
```cpp
using req_resp = callback<const request&, response&>;
using req_resp_next = callback<const request&, response&, next&>;

struct router;

using route_handler = boost::variant<req_resp, req_resp_next, router>;
```

#### *Description*
Route handler contains a union of following handler signatures.
```cpp
void(request, response)
void(request, response, next)
router
```
A matching HTTP request will execute route handlers in order they registered in a [[rest::router]].

#### *See also*
[[rest::callback]]<br>
[[rest::request]]<br>
[[rest::response]]<br>
[[rest::next]]

