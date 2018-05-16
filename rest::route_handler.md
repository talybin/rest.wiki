Route handler middleware

#### *Synopsis*
Defined in header <[rest/router.hpp](/talybin/rest/blob/master/rest/router.hpp)>
```cpp
template <class... Args>
using callback = std::function<void(Args...)>;

using req_resp = callback<const request&, response&>;
using req_resp_next = callback<const request&, response&, next&>;

struct router;

using route_handler = boost::variant<req_resp, req_resp_next, router>;
```

#### *Description*
Route handler contains a union of following signatures
```
void(request, response)
void(request, response, next)
router
```
A matching HTTP request will execute route handlers in order they registered in a [[rest::router]].
