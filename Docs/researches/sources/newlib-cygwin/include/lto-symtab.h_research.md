# Research: sources/newlib-cygwin/include/lto-symtab.h

## Purpose

`lto-symtab.h` defines the small enum vocabulary used for GCC LTO plugin symbol-table entries. It classifies whether a symbol is defined, weak, undefined, or common, and records symbol visibility.

## Important APIs/Data Structures

`enum gcc_plugin_symbol_kind` contains `GCCPK_DEF`, `GCCPK_WEAKDEF`, `GCCPK_UNDEF`, `GCCPK_WEAKUNDEF`, and `GCCPK_COMMON`. `enum gcc_plugin_symbol_visibility` contains `GCCPV_DEFAULT`, `GCCPV_PROTECTED`, `GCCPV_INTERNAL`, and `GCCPV_HIDDEN`. The include guard is `GCC_LTO_SYMTAB_H`.

## Control Flow

There is no executable control flow. LTO producers and consumers attach these enum values to symbol records, and linker plugin code uses them to choose resolution and visibility behavior during whole-program optimization and final link.

## Dependencies

This header has no includes and no external type dependencies. It depends on GCC/plugin consumers preserving enum numeric ordering when exchanging serialized or ABI-sensitive symbol information.

## Integration Points

The file integrates GCC LTO metadata with linker plugin interfaces. It is a shared contract for symbol definition strength and visibility, allowing linkers and LTO readers to reason about duplicate definitions, unresolved references, common symbols, and exported symbol visibility.

## Risks

Because the enums are small and externally meaningful, changing order or inserting values can break ABI or serialized data expectations. The header does not encode resolution policy; callers must correctly combine kind and visibility with linker rules.

## Test/Build Signals

Build signals are clean inclusion by GCC LTO plugin code and linkers without extra dependencies. Runtime signals include correct resolution of strong, weak, undefined, weak undefined, and common symbols, plus visibility preservation for default, protected, internal, and hidden symbols in LTO links.
