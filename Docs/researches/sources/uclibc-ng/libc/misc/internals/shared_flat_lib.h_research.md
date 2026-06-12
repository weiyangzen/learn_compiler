# Research: sources/uclibc-ng/libc/misc/internals/shared_flat_lib.h

## Purpose
`shared_flat_lib.h` defines the shared-flat library descriptor used to emulate ELF-like initialization and finalization.

## Important APIs/Data Structures
- `struct shared_flat_lib` contains `prev`/`next` links, preinit/init/fini array start/end pointers, and `_init`/`_fini` function pointers.
- Extern globals `__first_shared_lib` and `__last_shared_lib` declare the list anchors.
- The include guard is `__SHARED_FLAT_LIB__`.

## Control Flow
This header has no runtime control flow. It supplies the structure layout shared by the registration object and the init/fini walker.

## Dependencies
- Included by the listed `shared_flat_add_library.c` and `shared_flat_initfini.c`.
- Depends on linker-provided function-pointer arrays stored by registration code.
- Shared-flat build configuration controls whether users of this header are compiled.

## Integration Points
- Defines the ABI contract between shared-flat registration and execution code.
- Keeps constructor/destructor ordering metadata in a single common layout.
- Supports flat-format libraries that can contain preinit arrays as part of a shared executable image.

## Risks
- Any layout change must be coordinated with all objects that initialize or traverse the structure.
- Function-pointer array bounds must be valid half-open ranges.
- The global list has no locking; registration is expected during startup, not concurrently.

## Test/Build Signals
- Compilation of shared-flat objects should include this header without duplicate struct definitions.
- Tests should check that initialized `struct shared_flat_lib` literals match traversal expectations.
- Non-shared-flat builds should not require this header at runtime.
