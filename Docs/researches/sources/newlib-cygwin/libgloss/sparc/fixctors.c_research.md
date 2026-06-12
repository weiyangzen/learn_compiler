# Research: sources/newlib-cygwin/libgloss/sparc/fixctors.c

## Purpose
This file repairs byte-swapped static constructor and destructor tables on broken little-endian a.out SPARC targets.

## Important APIs/Data Structures
It references external `__CTOR_LIST__[]` and `__DTOR_LIST__[]`, and defines internal `byte_swap`, `fix_table`, plus public `__fix_ctors`.

## Control Flow
`fix_table` reads the table length word. If the low 16 bits are zero and high 16 bits are nonzero, it treats the table as byte-swapped and swaps each word until a null terminator. `__fix_ctors` applies this to constructors and destructors.

## Dependencies
It depends on GCC constructor/destructor table layout and external symbols emitted by the toolchain/linker.

## Integration Points
`erc32-crt0.S` calls `__fix_ctors` before `main`, making constructor handling usable on affected targets.

## Risks
The detection is heuristic and would misclassify an exact multiple of 64K constructors, although the comment notes this is unlikely. It mutates linker-generated tables in place.

## Test/Build Signals
Build signals are link resolution of constructor symbols. Runtime tests should include a static constructor/destructor on the affected object format and verify it runs exactly once.
