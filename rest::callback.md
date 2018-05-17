The callback type

#### *Synopsis*
Defined in header <[rest/router.hpp](/talybin/rest/blob/master/rest/router.hpp)>
```cpp
template <class... Args>
using callback = std::function<void(Args...)>;
```

#### *Description*
Callback type used to store middleware handlers.
