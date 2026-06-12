# Research: sources/valgrind/coregrind/m_demangle/cplus-dem.c

## Purpose

`cplus-dem.c` is the top-level libiberty-style demangling dispatcher in Valgrind's demangler copy. It maintains the current demangling style, maps user-facing style names to style enum values, and routes a mangled symbol to Rust, GNU V3 C++, Java, GNAT Ada, or D demanglers according to option bits and the global default style.

The file also contains an Ada/GNAT demangler implementation. Like the companion C++ V3 file, it is imported from GCC/libiberty with upstream config and libc includes disabled under `#if 0 /* in valgrind */`, then integrated through `vg_libciface.h`, `ansidecl.h`, `demangle.h`, and `safe-ctype.h`.

## Important APIs And Data Structures

- `enum demangling_styles current_demangling_style`: global default style, initialized to `auto_demangling`.
- `const struct demangler_engine libiberty_demanglers[]`: style table containing style name strings, enum values, and descriptions for no demangling, automatic selection, GNU V3, Java, GNAT, D, and Rust.
- `cplus_demangle_set_style(enum demangling_styles style)`: validates and installs a new global style, returning `unknown_demangling` for invalid values.
- `cplus_demangle_name_to_style(const char *name)`: translates a style string to an enum by scanning `libiberty_demanglers`.
- `ML_(cplus_demangle)(const char *mangled, int options)`: main public dispatcher used by Valgrind's namespaced build macros.
- `ada_demangle(const char *mangled, int option)`: GNAT/Ada-specific demangler that returns a demangled string or a bracketed fallback.

The dispatcher relies on macros from `demangle.h` such as `DMGL_STYLE_MASK`, `RUST_DEMANGLING`, `AUTO_DEMANGLING`, `GNU_V3_DEMANGLING`, `JAVA_DEMANGLING`, `GNAT_DEMANGLING`, and `DLANG_DEMANGLING`.

## Control Flow

`cplus_demangle_set_style` and `cplus_demangle_name_to_style` both scan `libiberty_demanglers` until the sentinel entry with `unknown_demangling`. The setter updates `current_demangling_style` only for a known style.

`ML_(cplus_demangle)` first handles `no_demangling` by returning `xstrdup(mangled)`. If the caller did not provide a style in `options`, it ORs in the current global style masked by `DMGL_STYLE_MASK`.

Dispatch order is important. For Rust or automatic mode, it tries `rust_demangle` first because legacy Rust symbols can overlap GNU V3 encodings; if Rust succeeds or Rust was explicitly requested, it returns that result. For GNU V3 or automatic mode, it calls `cplus_demangle_v3`; if it succeeds or GNU V3 was explicitly requested, it returns. Java mode calls `java_demangle_v3`; GNAT mode calls `ada_demangle`; D or automatic mode calls `dlang_demangle`. If no selected demangler succeeds, the function returns the last `ret` value, which is `NULL` in the fallthrough path.

`ada_demangle` strips a leading `_ada_`, requires a lowercase initial unit name, then scans Ada entity segments. It copies lowercase identifiers, maps `O...` operator encodings to quoted operator names, handles task/protected/enumeration/stream/controlled-type suffixes, converts `__` separators to dots, skips overload numbers, decodes selected special names such as elaboration and size/alignment forms, and validates nested/entry-body suffix syntax. On unknown input, it frees any partial result and returns either the original angle-bracketed symbol or the original string unchanged if it already starts with `<`.

## Dependencies

Active includes are `vg_libciface.h`, `ansidecl.h`, `demangle.h`, and `safe-ctype.h`. Upstream includes for `config.h`, `string.h`, `stdlib.h`, `demangle.h`, and `libiberty.h` are disabled in this Valgrind copy.

The file depends on demangler declarations for the style enum/table structures, option macros, and external demangler functions: `rust_demangle`, `cplus_demangle_v3`, `java_demangle_v3`, `dlang_demangle`, and `ada_demangle`. It uses compatibility allocation/string helpers such as `xstrdup`, `XNEWVEC`, `XDELETEVEC`, `strlen`, `strcmp`, `strncmp`, `memcpy`, `strcpy`, and `sprintf`.

Character classification in `ada_demangle` uses `safe-ctype.h` macros such as `ISLOWER` and `ISDIGIT`, keeping behavior independent of locale-sensitive libc ctype tables.

## Integration Points

This is the integration layer between Valgrind callers and individual language demanglers. Callers normally enter through `ML_(cplus_demangle)`, while style configuration tools can use `cplus_demangle_set_style` and `cplus_demangle_name_to_style`.

`cp-demangle.c` provides `cplus_demangle_v3` and `java_demangle_v3`, so changes in those APIs directly affect this dispatcher. Rust and D demanglers are separate implementations referenced here. GNAT/Ada is implemented locally in this file, so Ada behavior changes do not need another source file in this subset.

The `ML_` macro namespacing ties the public `cplus_demangle` symbol into Valgrind's coregrind naming scheme. The global `current_demangling_style` means style changes are process-global rather than per-call unless the caller provides explicit style bits in `options`.

## Risks

Dispatch precedence is behaviorally significant. Moving Rust after GNU V3 would regress legacy Rust names in automatic mode because the file explicitly notes overlap with GNU V3. Similarly, changing explicit-style short-circuit behavior could make a requested demangler silently fall through to another language.

The global `current_demangling_style` is mutable shared state. Callers that expect independent style choices must pass explicit style bits; otherwise concurrent or interleaved style changes may affect later calls.

`ada_demangle` performs manual parsing and preallocates output as `strlen(mangled) + 8`. The comments justify this by saying most transformations shrink and special expansions are bounded. Any new Ada expansion that grows more than expected must revisit that allocation.

Unknown Ada input intentionally returns a non-NULL bracketed fallback rather than `NULL`. That differs from GNU V3 failure behavior and matters to dispatcher callers that treat non-NULL as a successful demangle in explicit GNAT mode.

## Test And Build Signals

Build signals include successful compilation with Valgrind's active headers and disabled upstream include blocks. The style table should terminate with the `unknown_demangling` sentinel and should remain consistent with style string macros from `demangle.h`.

Functional tests should cover style-name lookup, invalid style rejection, `no_demangling` returning a duplicate input string, automatic dispatch order, explicit GNU V3/Java/GNAT/D/Rust behavior, and fallthrough returning `NULL` when no automatic demangler recognizes a name.

Ada-specific tests should include `_ada_` prefix stripping, lowercase unit names, nested `__` separators, encoded operators, overload-number skipping, stream attributes, controlled-type operations, special elaboration/size/alignment names, malformed uppercase/lowercase transitions, and the angle-bracket fallback path.
