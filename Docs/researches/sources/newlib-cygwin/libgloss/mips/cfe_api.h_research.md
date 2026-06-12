# Research: sources/newlib-cygwin/libgloss/mips/cfe_api.h

## Purpose
Public CFE API header for applications and libgloss code. It declares firmware constants, the public firmware info structure, customization hooks, and the CFE call prototypes.

## Important APIs/data structures
Defines CFE seals, memory types, flags, standard handles, device classes, cache flags, firmware flags, and `cfe_fwinfo_t`. Declares weak memory customization hooks `__libcfe_stack_size` and `__libcfe_mem_limit`, allocator helpers, and all CFE API functions.

## Control flow
Preprocessor customization maps API names into implementation namespace names when `CFE_API_IMPL_NAMESPACE` is enabled. It also maps `cfe_strlen` to standard `strlen` in this environment.

## Dependencies
Depends on `<stdint.h>` and `<string.h>`. It assumes the build can provide standard fixed-width integer and pointer integer types.

## Integration points
Included by CFE implementation files and CFE-aware application code. The weak hooks allow user objects to override memory layout without changing libgloss.

## Risks
Namespace remapping means declarations and definitions must be compiled with consistent macros. The header exports 64-bit argument types even for 32-bit targets, so ABI handling must match `cfe_api.c`.

## Test/build signals
Build signals include duplicate or missing symbols if namespace macros disagree. Runtime validation should confirm `cfe_getfwinfo`, console handles, and allocator hooks match the firmware environment.
