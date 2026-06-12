# Research: sources/uclibc-ng/include/dlfcn.h

## Purpose
This header declares runtime dynamic loading APIs for shared objects.

## Important APIs/Data Structures
It includes `<bits/dlfcn.h> for mode flags`, `defines internal __RTLD_SECURE`, `GNU handles RTLD_NEXT and RTLD_DEFAULT`, `declares dlopen`, `dlclose`, `dlsym`, `and dlerror`, `and exposes GNU Dl_info plus dladdr. Unsupported glibc namespace/version/info APIs are present inside #if 0`.

## Control Flow
There is no implementation flow. Feature macros control GNU extensions, and unsupported sections are compiled out for uClibc.

## Dependencies
It depends on `<features.h>`, `<stddef.h>`, `<bits/dlfcn.h>`, and the dynamic loader/libdl implementation.

## Integration Points
Applications use this header for plugin loading and symbol lookup. The dynamic linker must honor the declared handles and flags.

## Risks
Not all glibc `dlfcn.h` extensions are supported. `dlerror` state is reset by each call, so callers must copy messages promptly if needed.

## Test/Build Signals
Link a program using `dlopen`, `dlsym`, `and dlclose; GNU-extension tests can call dladdr when __USE_GNU` is active.
