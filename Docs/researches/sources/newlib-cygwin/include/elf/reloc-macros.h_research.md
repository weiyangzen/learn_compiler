# Research: sources/newlib-cygwin/include/elf/reloc-macros.h

## Purpose
Provides a shared macro DSL used by target ELF headers to define relocation numbers once and expand them either into enums or into relocation-name lookup functions.

## Important APIs/Data Structures
Exports `START_RELOC_NUMBERS`, `RELOC_NUMBER`, `FAKE_RELOC`, `EMPTY_RELOC`, and `END_RELOC_NUMBERS`. In the default mode these generate an enum. When `RELOC_MACROS_GEN_FUNC` is defined, they generate a static function that switches on relocation number and returns the relocation name string, ignoring `FAKE_RELOC` and `EMPTY_RELOC` entries.

## Control Flow
Default expansion has no runtime flow. Function-generation mode emits a `switch (rtype)` with one `case` per `RELOC_NUMBER` and a `default: return NULL`.

## Dependencies
The header is standalone and protected by `_RELOC_MACROS_H`.

## Integration Points
Every architecture-specific ELF relocation header in this group depends on these macros. Binutils `readelf` can define `RELOC_MACROS_GEN_FUNC` to reuse target relocation tables for display.

## Risks
`END_RELOC_NUMBERS` uses the previous enum value plus one unless an explicit value is supplied, so trailing fake aliases can make max sentinels misleading. `FAKE_RELOC` values appear in enums but not generated name functions.

## Test/Build Signals
Signals include successful compilation of all target headers in default enum mode and readelf-style function-generation mode. Tests should include sparse values, fake relocations, empty relocations, and explicit max sentinel assignments.
