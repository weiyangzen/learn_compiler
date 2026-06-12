# Research: sources/uclibc-ng/libc/misc/internals/shared_flat_initfini.c

## Purpose
`shared_flat_initfini.c` owns the global shared-flat library list and runs registered preinit/init/fini hooks in dependency order.

## Important APIs/Data Structures
- Global pointers `__first_shared_lib` and `__last_shared_lib` are the list anchors.
- `void __shared_flat_init(void) runs preinit arrays`, `_init`, and init arrays from head to tail.
- `void __shared_flat_fini(void)` runs fini arrays in reverse element order and then `_fini` from tail to head.
- `struct shared_flat_lib` comes from `shared_flat_lib.h`.

## Control Flow
`__shared_flat_init` first walks the list forward and calls every preinit-array entry, then walks forward again calling each library `_init` hook and init-array entries. `__shared_flat_fini` walks the list backward; for each library it calls the fini-array entries from end to start and then the `_fini` hook.

## Dependencies
- The listed `shared_flat_lib.h` declarations.
- List entries registered by `shared_flat_add_library.c`.
- Linker-generated constructor/destructor arrays stored in each list node.
- Shared-flat configuration selected by the internals makefile.

## Integration Points
- Provides process-level constructor/destructor orchestration for shared-flat binaries.
- Integrates with `__uClibc_main` when shared-flat initialization/finalization hooks are passed as app init/fini routines.
- Maintains ELF-like ordering despite the flat binary format.

## Risks
- Null or corrupt list links will skip libraries or walk invalid memory.
- Constructor exceptions are not handled; a failing hook can abort startup.
- Finalizers must run in exact reverse order to respect dependencies.
- Preinit arrays are allowed for libraries here, unlike ordinary ELF expectations, so consumers must understand shared-flat semantics.

## Test/Build Signals
- Shared-flat tests should verify preinit runs before init, init runs head-to-tail, and fini runs tail-to-head with per-library fini arrays reversed.
- Builds should provide these globals exactly once.
- Configurations without shared-flat support should omit this object.
