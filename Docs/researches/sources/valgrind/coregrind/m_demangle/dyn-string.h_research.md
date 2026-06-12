# Research: sources/valgrind/coregrind/m_demangle/dyn-string.h

## Purpose
This header declares the growable dynamic string API used by libiberty-derived demangler code. It defines the storage layout, convenience access macros, and mutation/query function prototypes.

## Important APIs/Data Structures
- `typedef struct dyn_string *dyn_string_t`.
- `struct dyn_string` fields: `allocated`, `length`, and nul-terminated `char *s`.
- Macros: `dyn_string_length`, `dyn_string_buf`, and `dyn_string_compare`.
- Function prototypes cover lifecycle, resizing, clear/copy, prepend/insert/append, substring, and equality operations.

## Control Flow
The header has no runtime control flow. It establishes the expected lifecycle: initialize or allocate a dynamic string, mutate it through copy/insert/append helpers, optionally release the backing buffer, then delete when done.

## Dependencies
- Uses `strcmp` in `dyn_string_compare`, so includers must have a compatible declaration or macro mapping in scope.
- Wraps declarations in `extern "C"` for C++ compatibility.
- Paired implementation is `dyn-string.c`, which provides Valgrind-compatible allocation behavior.

## Integration Points
- Included by `dyn-string.c` and any demangler source using libiberty's dynamic string abstraction.
- The field layout is part of the macro contract: direct macro access depends on implementation maintaining `length` and `s`.
- Works under `vg_libciface.h` when used in Valgrind-adapted sources.

## Risks
- Public macros expose internals and bypass validation.
- `int` sizes limit maximum representable buffer lengths.
- `dyn_string_compare` assumes both strings are initialized and nul-terminated.

## Test/Build Signals
- Build signals are no duplicate declaration conflicts and successful C/C++ inclusion.
- Tests should validate that macro values agree with mutation results from `dyn-string.c`.
- Static analysis should flag direct field misuse by consumers outside the intended libiberty compatibility layer.
