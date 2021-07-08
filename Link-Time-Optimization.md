To use, LLVM, GCC, and binutils should have LTO support.

When building, set these flags:
```
CFLAGS="-flto"
CXXFLAGS="-flto"
AR=llvm-ar
RANLIB=llvm-ranlib
```

* assumes lld is the default linker