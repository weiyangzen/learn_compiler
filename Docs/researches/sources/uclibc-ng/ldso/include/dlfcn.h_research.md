# Research: sources/uclibc-ng/ldso/include/dlfcn.h

## Purpose
Defines libdl-facing dynamic loading constants and `dladdr` information structure for the loader include subtree.

## Important APIs/Data Structures
Includes `bits/dlfcn.h`, `defines RTLD_NEXT and RTLD_DEFAULT`, `and typedefs Dl_info with dli_fname`, `dli_fbase`, `dli_sname`, `and dli_saddr`.

## Control Flow
The guarded header only includes feature and dlfcn bit definitions, then exposes constants and the structure.

## Dependencies
Depends on `features.h` and `bits/dlfcn.h`, which supplies mode flags such as `RTLD_NOW` and related platform definitions.

## Integration Points
Consumed by libdl implementation and by dynamic-loader internals that need the public dlfcn constants or `Dl_info` shape.

## Risks
`RTLD_NEXT` and `RTLD_DEFAULT` sentinel values must match the implementation of `dlsym` lookup. `Dl_info` layout is public ABI.

## Test/Build Signals
Compile and runtime tests should cover `dlopen`, `dlsym with RTLD_NEXT and RTLD_DEFAULT`, `dladdr`, `and ABI compatibility of Dl_info`.
