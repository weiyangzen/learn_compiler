# Research: sources/newlib-cygwin/winsup/cygwin/include/dlfcn.h

## Purpose
Declares the POSIX dynamic-loading API (`dlopen`, `dlsym`, `dlclose`, `dlerror`) plus Cygwin fork-reload and symbol-address extensions.

## Important APIs/Data Structures
Important declarations include functions `dlopen`, `dlsym`, `dlclose`, `dlerror`, `dlfork`, `dladdr`; structs `Dl_info`; typedefs `Dl_info`; and macros/constants `FORK_RELOAD`, `FORK_NO_RELOAD`, `RTLD_DEFAULT`, `RTLD_LOCAL`, `RTLD_LAZY`, `RTLD_NOW`, `RTLD_GLOBAL`, `RTLD_NODELETE`, `RTLD_NOLOAD`, `RTLD_DEEPBIND`. The header role is standard Unix/POSIX compatibility include, C/C++ linkage guarded declarations, function prototype provider, ABI data-layout provider.

## Control Flow
At compile time, the include path enters through the `_DLFCN_H` guard; then imports `sys/cdefs.h`, `limits.h` before exposing local declarations; conditional blocks gate declarations on `_DLFCN_H`, `__cplusplus`, `__GNU_VISIBLE`; consumer control flow is external: callers allocate any required structures, invoke the declared API, and interpret returned status values or filled buffers.

## Dependencies
direct includes: `sys/cdefs.h`, `limits.h`.

## Integration Points
Integrates build-time feature selection and runtime ABI compatibility with Cygwin DLL loading, exported symbols, and version negotiation.

## Risks
structure and typedef changes can break ABI or binary compatibility; macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; link callers against the Cygwin/Newlib runtime implementations for the declared functions; check `sizeof`, alignment, and field-offset expectations for exported structures on supported architectures; preprocessor tests should confirm important constants remain available with expected values.
