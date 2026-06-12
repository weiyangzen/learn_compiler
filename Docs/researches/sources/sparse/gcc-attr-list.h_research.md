# Research: sources/sparse/gcc-attr-list.h

## Purpose
`gcc-attr-list.h` is an X-macro list of GCC-style attribute identifiers accepted or recognized by sparse.

## Important APIs/Data Structures
- The only interface is repeated `GCC_ATTR(name)` invocations.
- Names include function, variable, ABI, target, sanitizer, visibility, interrupt, memory-section, and warning-related attributes.

## Control Flow
There is no direct control flow. Including files define `GCC_ATTR` before including this header to generate enums, tables, identifiers, or parser handlers.

## Dependencies
The file is intentionally dependency-free and has no include guard because X-macro lists may be included multiple times with different macro definitions.

## Integration Points
Attribute parsing and keyword/identifier initialization code include this list to keep GCC attribute names centralized. It helps sparse tolerate or model compiler-specific annotations during parsing/evaluation.

## Risks
Because entries are raw macro invocations, a missing `GCC_ATTR` definition at include time causes compile errors. Name additions can affect generated tables globally, and duplicates or misspellings may change parser behavior.

## Test/Build Signals
Build tests should include all translation units that expand this list. Parser tests should cover representative attributes such as `aligned`, `format`, `nonnull`, `noreturn`, `section`, `visibility`, and target-specific attributes.
