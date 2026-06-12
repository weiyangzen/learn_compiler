# Research: sources/valgrind/coregrind/m_demangle/cp-demangle.h

## Purpose

`cp-demangle.h` is the internal shared interface for the GNU C++ V3 ABI demangler. It defines parser state, builtin/operator metadata records, input cursor macros, and declarations exported from `cp-demangle.c` for companion demangler internals. The header explicitly states that it is shared by `cp-demangle.c` and `cp-demint.c` and should not be included by unrelated files.

## Important APIs And Data Structures

- `struct demangle_operator_info`: records an operator's mangled code, printed name, printed-name length, and argument count.
- `enum d_builtin_type_print`: describes how literal values of builtin types should be printed, including signed/unsigned integer suffixes, bool, float, void, and default typed output.
- `struct demangle_builtin_type_info`: records C++ type name, Java type name, both lengths, and the `d_builtin_type_print` strategy.
- `struct d_info`: the main parser context passed through parse functions. It stores the original input (`s`/`send`), current cursor (`n`), option bits, component arena (`comps`, `next_comp`, `num_comps`), substitution array (`subs`, `next_sub`, `num_subs`), last parsed name for constructors/destructors, expansion estimate, expression/conversion flags, unresolved-name grammar state, and recursion level.
- Cursor macros: `d_peek_char`, `d_peek_next_char`, `d_advance`, `d_check_char`, `d_next_char`, and `d_str`.
- Shared declarations: `cplus_demangle_operators[]`, `cplus_demangle_builtin_types[]`, `cplus_demangle_mangled_name`, `cplus_demangle_type`, and `cplus_demangle_init_info`.

`D_BUILTIN_TYPE_COUNT` is fixed at 36 and must match the builtin table defined in `cp-demangle.c`.

## Control Flow

This header does not implement demangling control flow itself, but it defines the state and primitive cursor operations that every parser routine uses. A caller initializes `struct d_info` through `cplus_demangle_init_info`, attaches allocated `demangle_component` and substitution storage, and then calls parse entry points such as `cplus_demangle_mangled_name` or `cplus_demangle_type`.

The cursor macros implement the low-level parse loop style used throughout `cp-demangle.c`: inspect the next byte, optionally check/consume a specific byte, advance by a known count, or return the current substring pointer. The comments document safety rules for avoiding reads past the terminating NUL byte, especially for `d_peek_next_char`, `d_advance`, and `d_check_char(di, '\0')`.

When `CHECK_DEMANGLER` is defined, `d_peek_next_char` and `d_advance` become inline functions that abort on unsafe use. In normal builds they are direct macros for speed.

## Dependencies

The header depends on `struct demangle_component`, `enum gnu_v3_ctor_kinds`, and related demangle declarations being available from `demangle.h` before or alongside this header. It also uses `size_t` in `cplus_demangle_init_info`, so an including translation unit must provide the standard size type.

`abort()` is referenced by the `CHECK_DEMANGLER` inline functions. The header uses `IN_GLIBCPP_V3` to decide whether shared symbols should be declared `static` or `extern` through `CP_STATIC_IF_GLIBCPP_V3`.

## Integration Points

`cp-demangle.c` includes this header after `demangle.h` and defines the declared tables and functions. Companion internals such as `cp-demint.c` can include the same header to parse or inspect components with the same `struct d_info` contract.

The public boundary is intentionally narrow. External demangler consumers should use declarations in `demangle.h`; this header is for the internal parser/printer implementation and keeps ABI grammar state private to the demangler subsystem.

The `IN_GLIBCPP_V3` conditional is a build integration point: in that mode, functions and data that are normally externally visible become translation-unit-local via `CP_STATIC_IF_GLIBCPP_V3`, matching the symbol-hiding strategy in `cp-demangle.c`.

## Risks

`struct d_info` is a shared mutable state layout. Adding, removing, or reordering fields can break companion code that expects to save/restore parser state or initialize every field consistently. In particular, `last_name`, `expansion`, `is_expression`, `is_conversion`, and `unresolved_name_state` influence subtle grammar behavior.

The cursor macros are deliberately low-level and can read past valid input if callers violate the documented rules. Enabling `CHECK_DEMANGLER` can catch some misuse, but normal builds rely on parser discipline.

`D_BUILTIN_TYPE_COUNT` must stay synchronized with `cplus_demangle_builtin_types` in `cp-demangle.c`. A mismatch can cause missed types or out-of-bounds table use.

The `CP_STATIC_IF_GLIBCPP_V3` macro changes linkage. Incorrect build flags could hide symbols needed by companion files or export symbols that were expected to be private.

## Test And Build Signals

Build signals are strongest: `cp-demangle.c` and any companion internal file must compile with this header in both normal and `IN_GLIBCPP_V3` modes. `CHECK_DEMANGLER` builds should also compile and should fail fast on unsafe cursor use during parser tests.

Runtime signals come from demangling tests that stress parser cursor behavior: empty strings, one-character truncations, malformed suffixes, nested names, substitutions, conversion operators, and type-only demangling. Any change to this header should be validated by exact demangled output comparisons and by malformed-input tests that return failure rather than reading out of bounds.
