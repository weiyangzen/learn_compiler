# Research: sources/rust/library/core/src/num/imp/mod.rs

## Purpose

`num/imp/mod.rs` is the module hub for internal numeric routines separated from public APIs. It declares formatting, parsing, integer helper, math binding, panic, and trait modules and re-exports the internal numeric traits used across the implementation.

## Important APIs and Data Structures

- Conditional public test modules under `not(no_fp_fmt_parse)`: `bignum`, `dec2flt`, `diy_float`, and `flt2dec`.
- Always-present modules: `fmt`, `int_bits`, `int_log10`, `int_sqrt`, `libm`, `overflow_panic`, and private `traits`.
- Re-exported traits: `Float`, `FloatExt`, and `Int`.

## Control Flow

The file has no runtime control flow. Compile-time `cfg(not(no_fp_fmt_parse))` determines whether floating-point formatting/parsing modules are available.

## Dependencies

It depends on the listed sibling modules existing and on conditional build configuration for floating-point formatting/parsing support.

## Integration Points

Most files in this work item import traits or sibling modules through `crate::num::imp`. Public primitive numeric APIs elsewhere in core build on these internal implementations.

## Risks

Visibility choices matter: some modules are public only for tests and unstable internal features, while others are crate-private. Changing `cfg` gates can break no-float-format builds or expose internals unintentionally.

## Test and Build Signals

Signals include core builds with and without `no_fp_fmt_parse`, test builds that access unstable internal modules, and downstream numeric APIs still resolving `Float`, `FloatExt`, and `Int` through this hub.
