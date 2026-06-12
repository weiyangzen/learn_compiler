# Research: sources/meson/mesonbuild/arglist.py

## Purpose
Defines Meson's `CompilerArgs`, a mutable sequence wrapper for compiler and linker arguments that preserves necessary ordering while deduplicating or overriding arguments when safe.

## Important APIs/Data Structures
Important data structures are `Dedup` (`NO_DEDUP`, `UNIQUE`, `OVERRIDDEN`), `UNIXY_COMPILER_INTERNAL_LIBS`, and `CompilerArgs`. `CompilerArgs` stores a compiler/linker object, `_container`, deferred `pre` and `post` buffers, and `needs_override_check`. Class-level tuples/regexes define which prefixes, suffixes, and standalone args can be deduplicated or prepended.

## Control Flow
Arguments appended through `append`, `extend`, or `+=` are classified by `_can_dedup`; unique duplicates are skipped, overridden args mark the object for later merge, and prepended args enter a front buffer. `flush_pre_post` lazily merges buffers into `_container`, filtering overridden values without expensive deletions. Sequence operations flush first. `to_native` flushes and delegates conversion to `compiler.unix_args_to_native`. Direct append/extend paths preserve order for flags where order matters, with special handling for absolute paths and linker flags.

## Dependencies
Depends on Python `collections`, `enum`, `os.path`, `re`, `functools.lru_cache`, typing, and compiler/static-linker objects that implement `unix_args_to_native`.

## Integration Points
Integrates with Meson's compiler and linker argument construction across build target generation, dependency handling, and native conversion for compiler families.

## Risks
Risks include unsafe dedup classification causing changed compiler/linker semantics, non-commutative addition surprising callers, lazy flush interactions with direct `_container` assumptions, regex overmatching shared libraries, and class-level dedup tables needing compiler-specific specialization.

## Test/Build Signals
Signals include unit tests for argument ordering, include/library path override behavior, repeated internal libraries, native conversion, equality/copy semantics, and linker command lines for static libraries where order matters.
