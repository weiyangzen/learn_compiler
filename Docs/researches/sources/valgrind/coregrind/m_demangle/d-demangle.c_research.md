# Research: sources/valgrind/coregrind/m_demangle/d-demangle.c

## Purpose
This file implements the D language demangler used by Valgrind's demangling layer. It accepts symbols beginning with `_D`, parses D qualified names, types, templates, literals, back references, attributes, and calling conventions, and returns a heap-allocated human-readable name. It is libiberty-derived code adapted to Valgrind through `vg_libciface.h`.

## Important APIs/Data Structures
- Public API: `dlang_demangle(const char *mangled, int option)` returns a demangled `char *` or `NULL`.
- Local `string` stores a growable output buffer with base pointer, write pointer, and allocation end pointer.
- `struct dlang_info` carries the original symbol base and the most recent back-reference position to reject recursive backrefs.
- Parser helpers include `dlang_number`, `dlang_hexdigit`, `dlang_decode_backref`, `dlang_backref`, `dlang_type`, `dlang_function_type`, `dlang_parse_qualified`, `dlang_parse_template`, `dlang_template_args`, and `dlang_value`.

## Control Flow
`dlang_demangle` rejects null, empty, and non-`_D` inputs, initializes a local output string, special-cases `_Dmain` to `D main`, and otherwise initializes `dlang_info` before calling `dlang_parse_mangle`. `dlang_parse_mangle` skips `_D`, parses the qualified symbol, then consumes either artificial-symbol terminator `Z` or a trailing D type that is discarded from the final name. Qualified names are built component by component, optionally consuming nested function argument encodings and suffix type modifiers. Type parsing is recursive and handles modifiers, arrays, function/delegate types, classes/structs/enums/typedefs, tuples, primitives, and back references. Template parsing decodes symbol, type, value, and externally mangled parameters, while literal parsing covers integers, reals, strings, arrays, associative arrays, structs, and function literals.

## Dependencies
- Includes `vg_libciface.h` for Valgrind memory, string, assert, and libc compatibility macros.
- Includes `ansidecl.h`, `demangle.h`, and `safe-ctype.h`.
- Relies on safe character macros such as `ISDIGIT`, `ISALPHA`, `ISXDIGIT`, and `ISPRINT`.
- Allocates through the Valgrind demangle arena because `malloc`, `realloc`, and `free` are macro-mapped by `vg_libciface.h`.

## Integration Points
- Declared in `demangle.h` and called from `VG_(demangle)` in `demangle.c` when the selected symbol begins with `_D`.
- Returned buffers follow the same demangle arena ownership model as the other demanglers: callers use the returned pointer but do not free it directly.
- Works alongside C++/Rust/Ada demangling, sharing `DMGL_ANSI | DMGL_PARAMS` option values even though the local `option` parameter is unused.

## Risks
- The parser is deeply recursive across types, templates, values, and qualified names; malformed or adversarial names can stress stack depth despite some back-reference loop protection.
- Length-prefixed D identifiers and templates require precise bounds checks; missed overflow or truncation checks would expose out-of-bounds reads.
- Output construction uses a custom growable string that aborts on allocation failure under Valgrind's mapped `xmalloc` semantics.
- D mangling rules evolve, so this file can silently fail to demangle new encodings by returning `NULL`.

## Test/Build Signals
- Build signals are successful compilation of `m_demangle` with `safe-ctype.c`, `vg_libciface.h`, and the libiberty-derived demangler set.
- Useful behavioral tests include `_Dmain`, qualified module/function names, nested functions, templates with symbol/type/value parameters, UTF string literals, arrays, delegates, and malformed back references.
- Regression signals should check that failed parses return `NULL` rather than partial names and that `VG_(demangle)` falls back to the original symbol.
