# Research: sources/yasm/libyasm/xmalloc.c

## Purpose
Provides libyasm allocation wrappers that never return NULL and can be replaced through global function pointers.

## Important APIs/Data Structures
Defines global function pointers `yasm_xmalloc`, `yasm_xcalloc`, `yasm_xrealloc`, and `yasm_xfree`, initialized to `def_xmalloc`, `def_xcalloc`, `def_xrealloc`, and `def_xfree`.

## Control Flow
Each default allocator normalizes zero-size allocation requests to one byte, calls the corresponding C allocator, and calls `yasm__fatal("out of memory")` on failure. `def_xfree` ignores NULL and otherwise frees.

## Dependencies
Depends on `util.h`, `coretype.h`, `errwarn.h`, and the C allocation APIs. It conditionally undefines macros when `WITH_DMALLOC` is enabled.

## Integration Points
Integrates with all libyasm code that uses project allocation, including valparam, value, string duplication, and architecture modules.

## Risks
Risks include process termination instead of recoverable allocation errors, global function pointer replacement affecting all threads/users, and integer overflow still being the caller’s responsibility before allocation size calculation.

## Test/Build Signals
Build signal is libyasm compilation. Runtime signal is absence of NULL-handling code paths and deterministic fatal behavior under allocation failure tests, if present.
