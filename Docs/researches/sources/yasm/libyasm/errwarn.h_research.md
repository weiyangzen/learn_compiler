# Research: sources/yasm/libyasm/errwarn.h

## Purpose

`errwarn.h` defines libyasm's diagnostic interface: warning/error classes, fatal/internal-error hooks, single-error and queued-warning APIs, deferred `yasm_errwarns` collections, output callback types, and the gettext hook.

## Important APIs/Data Structures

- `yasm_warn_class` enumerates enableable warning classes such as general, unrecognized character, preprocessor, orphan label, uninitialized contents, size override, implicit size override, and segment-register-in-64-bit warnings.
- `yasm_error_class` is a bitmask-oriented enum where specialized classes share base-class bits; for example overflow is an arithmetic subclass and parse is a syntax subclass.
- Hook variables: `yasm_internal_error_`, `yasm_fatal`, and `yasm_gettext_hook` let embedders customize fatal behavior and translation.
- Error APIs: `yasm_error_clear`, `yasm_error_occurred`, `yasm_error_matches`, `yasm_error_set_va`, `yasm_error_set`, xref setters, and `yasm_error_fetch`.
- Warning APIs: `yasm_warn_clear`, `yasm_warn_occurred`, `yasm_warn_set_va`, `yasm_warn_set`, `yasm_warn_fetch`, class enable/disable functions, and disable-all.
- Deferred collection APIs: `yasm_errwarns_create/destroy`, `yasm_errwarn_propagate`, `yasm_errwarns_num_errors`, and `yasm_errwarns_output_all`.

## Control Flow

Users initialize diagnostics with `yasm_errwarn_initialize()`, set errors or warnings during parsing/assembly, then either fetch the immediate indicator or propagate it into a `yasm_errwarns` object for later line-sorted output. `yasm_error_occurred()` is usually a macro over `yasm_eclass` outside Doxygen builds, making error checks cheap but exposing the global indicator.

The output path is deliberately inverted: this header defines `yasm_print_error_func` and `yasm_print_warning_func`, while callers supply concrete printing behavior. This keeps libyasm's diagnostic collection independent from command-line formatting.

## Dependencies

The header relies on `YASM_LIB_DECL` for export decoration and on core opaque types such as `yasm_errwarns` and `yasm_linemap` being visible through the broader include environment. It uses standard C `va_list` and function-pointer types but does not include implementation-only queue structures.

## Integration Points

All listed implementation files that can fail or warn include this interface directly or indirectly. `file.c` uses warnings for escape handling and fatal errors for CWD failure, `floatnum.c` and `intnum.c` set arithmetic/value warnings and errors, `expr.c` reports circular and arithmetic simplification failures, and `insn.c` rewrites expression errors with operand context.

## Risks

- The macro form of `yasm_error_occurred()` bypasses a function boundary and exposes a global, which is fast but fragile for concurrency and ABI expectations.
- Error class matching depends on bitmask composition; new classes must preserve subclass relationships.
- Hook contracts state that fatal/internal-error functions must not return; returning would violate assumptions in callers.
- Fetch APIs transfer ownership of allocated strings to the caller, so leaks or double frees are easy if ownership is misunderstood.

## Test/Build Signals

Compile signals include all modules agreeing on opaque type declarations and exported symbol decoration. Behavioral tests should exercise class matching, fetch ownership, xref propagation, disabled warning classes, and output callback sequencing.
