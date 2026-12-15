### 0.20.12




* mulle-bunchobjects now only requires objc-compat



* set the isa directly on freshly allocated bunch slots instead of going through ``object_setClass``
* eliminates the NULL return from ``returns_nonnull`` ``_mulle_objc_object_get_isa`` during allocation

### 0.20.11

Various small improvements

### 0.20.10

Various small improvements

### 0.20.9

Various small improvements
