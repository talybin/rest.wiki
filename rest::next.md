Special middleware function that invoke next middleware in routers list.

#### *Synopsis*
Defined in header <[rest/next.hpp](/talybin/rest/blob/master/rest/next.hpp)>
```cpp
struct next
```

#### *Member Functions*
| Name | Description |
| ---- | ----------- |
| next | Costructor. Construct a next. |
| operator() | Call next middleware function. |
| safe_invoke | Safely invoke a function. Used internally. |
| err | Return current error if set. Used internally. |

#### *Description*
This function passed as argument to some middleware functions. If the current middleware function does not end the request-response cycle, it must call next() to pass control to the next middleware function. Otherwise, the request will be left hanging.<br>
In case of an error, the current middleware may call next() with an error description to invoke error middleware functions.

#### *See also*
[[rest::error]]
