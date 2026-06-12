# Research: sources/nasm/include/macros.h

## Purpose
`macros.h` defines the storage type used for lists of standard macro definitions supplied by NASM subsystems such as output formats.

## Important APIs/Data Structures
- `typedef const char * const macros_t;` represents immutable arrays/lists of macro definition strings.

## Control Flow
There is no runtime logic in this header.

## Dependencies
It has no include dependencies beyond its guard.

## Integration Points
`struct ofmt` in `nasm.h` uses `macros_t *stdmac` for output-format-provided standard macros. Preprocessor initialization code consumes these lists.

## Risks
The typedef encodes constness in a compact way; callers must preserve string and array lifetimes. Since there are no helper APIs here, misuse is caught only by compiler type warnings or runtime behavior elsewhere.

## Test/Build Signals
Build output formats that provide `stdmac` and assemble files relying on those standard macros.
