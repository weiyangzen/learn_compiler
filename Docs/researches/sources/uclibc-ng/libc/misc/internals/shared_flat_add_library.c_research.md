# Research: sources/uclibc-ng/libc/misc/internals/shared_flat_add_library.c

## Purpose
`shared_flat_add_library.c` registers one shared-flat library and its constructor/destructor arrays in the global shared-flat library list.

## Important APIs/Data Structures
- Static `struct shared_flat_lib this_lib` stores links, preinit/init/fini array bounds, and weak `_init`/`_fini` hooks.
- `void __shared_flat_add_library(void)` appends `this_lib` to `__first_shared_lib`/`__last_shared_lib`.
- Weak hidden externs cover `_init`, `_fini`, and linker-provided array symbols.

## Control Flow
At load/startup time the registration function sets `this_lib.prev` to the current tail. If a previous tail exists it links its `next` pointer to `this_lib`; otherwise it initializes the global head. It then updates the global tail to `this_lib`.

## Dependencies
- The listed `shared_flat_lib.h` structure and global list declarations.
- Linker-provided constructor/destructor array boundary symbols.
- Weak `_init` and `_fini` functions if present.
- Flat/shared-flat configuration selected by the internals makefile.

## Integration Points
- Allows each shared-flat library to participate in global init/fini ordering.
- The registered list is consumed by `shared_flat_initfini.c`.
- Provides ELF-like constructor behavior for flat binary formats.

## Risks
- Registration order determines initialization and finalization order; incorrect ordering can break dependencies between libraries.
- The static `this_lib` assumes one registration object per library image.
- Missing linker array symbols or weak hook semantics would leave invalid function ranges.
- Double registration could corrupt the doubly linked list.

## Test/Build Signals
- Shared-flat builds should include this object when configured.
- Tests should register multiple libraries and verify head/tail/prev/next order.
- Constructor tests should confirm `shared_flat_initfini.c` sees the same list entries.
