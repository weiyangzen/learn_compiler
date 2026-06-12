# Research: sources/newlib-cygwin/libgloss/crx/crti.S

## Purpose
Provides the prologue fragments for the `.init` and `.fini` sections so constructor and destructor code can be linked around architecture-specific setup. The file is 47 lines and belongs to the `crx` libgloss area.

## Important APIs/data structures
- Assembly/linker-visible labels: `_init`, `_fini`.

## Control flow
- The `.init` and `.fini` fragments save return state and create frames that later linked code can extend.

## Dependencies
- Runtime/link dependencies: C runtime `_init`, C runtime `_fini`.

## Integration points
- Integrated by the compiler/linker around constructor and destructor sections, paired with other crt objects to form complete `_init` and `_fini` routines.

## Risks
- The prologue/epilogue fragments must remain balanced with each other and with linker ordering, or constructors/destructors will return through a damaged frame.

## Test/build signals
- Constructor/destructor tests are the relevant signal: global constructors should run before `main` and destructors on `exit`.

## File-Specific Notes
- Notable implementation tokens are `_init`, `_fini`.
- Source comments identify the component as: Specialized code needed to support construction and destruction of file-scope objects in C++ and Java code, and to support exception handling.
