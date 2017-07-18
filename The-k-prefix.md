The `k` prefix for variables (e.g `kLevel`) is used for internally, with low-down in terms of the inheritance hierachy (e.g just `Level`). The prefix is used to distinguish the internal variable from the higher-up variable, which would, for example, be just `level`, of type `MyLevel`. You can make your non-prefixed variable point to your prefixed variable using getters and setters. E.g:
```kotlin
var myVar: HighT
    get() = kVar
    set(o) { kVar = o as LowT }
```