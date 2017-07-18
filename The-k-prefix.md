The `k` prefix for variables (e.g `kLevel`) is used for internally, with low-down in terms of the inheritance hierachy (e.g just `Level`). The prefix is used to distinguish the internal variable from the higher-up variable, which would, for example, be just `level`, of type `MyLevel`. You can make your non-prefixed variable point to your prefixed variable using getters and setters (or vice versa depending). E.g:
```kotlin

// if kVar from class - your var points to kVar
var myVar: HighT
    get() = kVar as? HighT ?: throw IllegalStateException("requires kVar to be HighT")
    set(o) { kVar = o as LowT }

// if kVar from interface - kVar points to your var
var kVar: LowT
    get() = myVar as LowT
    set(o) { myVar = o as? HighT ?: throw IllegalArgumentException("requires arg to be HighT")
```