# Research: sources/uclibc-ng/libc/pwd_grp/__pgsreader.c

## Purpose

`sources/uclibc-ng/libc/pwd_grp/__pgsreader.c` is a selector translation unit for the `__pgsreader` API. It does not implement the algorithm directly; it defines `L___pgsreader` and includes `"pwd_grp.c"` so the shared multi-source implementation emits just this symbol.

## Important APIs and Data Structures

The key data structure is the preprocessor contract: `L___pgsreader` selects the relevant conditional block in `"pwd_grp.c"`. The resulting exported API is `__pgsreader` in the `pwd/group parser` family. The emitted hidden helper reads database lines, skips comments/invalid records, and calls a selected parser.

## Control Flow

Compilation enters this wrapper, sets the selector macro, and preprocesses `"pwd_grp.c"`. Only the matching `#ifdef` block is compiled, so runtime control flow is the control flow of that selected function in the shared implementation.

## Dependencies

It depends on `"pwd_grp.c"` plus the headers used there. The wrapper has no independent runtime dependencies beyond the selected implementation and any feature macros set by the build configuration.

## Integration Points

This file integrates the shared `pwd/group parser` implementation with the build system as a separate object file, allowing uClibc-ng to keep one implementation body while producing normal libc symbols.

## Risks

Risks are mostly macro coupling. If the selector macro name diverges from the shared implementation, the object can compile without the intended symbol or emit the wrong variant. Reviewing behavior requires reading the included implementation, not this wrapper alone.

## Test and Build Signals

Build signals are successful preprocessing/compilation of this translation unit, symbol presence in the resulting libc object, and API tests for the selected function. For locale wrappers, tests should include builds with xlocale enabled.
