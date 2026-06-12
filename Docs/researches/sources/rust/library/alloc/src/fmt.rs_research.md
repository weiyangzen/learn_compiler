# Research: sources/rust/library/alloc/src/fmt.rs

## Purpose

This file is the `alloc::fmt` facade: it documents Rust's formatting language for allocation-backed formatting and re-exports the formatter traits, helper builders, and runtime argument types from `core::fmt`. Its only alloc-specific behavior is `format(args)`, which converts `core::fmt::Arguments` into an owned `String`.

The long module documentation explains compiler-checked format strings, positional and named arguments, width, fill/alignment, sign/alternate/zero flags, precision, escaping, formatting traits, and related macros. The compiler and macros produce `Arguments`; this module supplies the public surface and the heap-backed finalization into `String`.

## Important APIs/Data Structures

- Re-exported core types and traits: `Alignment`, `Error`, `Arguments`, `write`, `Binary`, `Octal`, `Debug`, `Display`, `DebugList`, `DebugMap`, `DebugSet`, `DebugStruct`, `DebugTuple`, `Formatter`, `Result`, `Write`, `LowerExp`, `UpperExp`, `LowerHex`, `Pointer`, and `UpperHex`.
- Unstable formatting option exports: `DebugAsHex`, `FormattingOptions`, and `Sign`.
- Stable function `format(args: Arguments<'_>) -> string::String`, gated behind `not(no_global_oom_handling)`.
- `format_inner` is a private nested helper that estimates capacity, constructs a `String`, writes formatted arguments into it, and asserts that writing into `String` cannot fail due to the sink itself.

## Control Flow

`format` first checks `Arguments::as_str()`. If the arguments represent a literal string with no runtime formatting work, it clones that literal via `ToOwned::to_owned`. Otherwise it calls `format_inner`.

`format_inner` asks the `Arguments` value for `estimated_capacity`, allocates a `String` with that capacity, and calls `String::write_fmt(args)`. The error path is treated as a formatting trait implementation bug because `String`'s `fmt::Write` implementation is infallible as a destination.

## Dependencies

- Depends on `core::fmt` for all formatting traits, builders, `Arguments`, and the low-level `write` implementation.
- Depends on `crate::string::String` when global OOM handling is available.
- Uses `crate::borrow::ToOwned::to_owned` for the literal fast path.
- Is called by the `format!` macro defined in `sources/rust/library/alloc/src/macros.rs`.

## Integration Points

- Compiler-expanded `format_args!` values can be passed to `alloc::fmt::format`.
- `format!` uses `$crate::fmt::format($crate::__export::format_args!(...))`, making this file the final allocation step for string interpolation.
- Formatter trait implementations elsewhere in `core` and `alloc` rely on the re-exported names so users can import them from `std::fmt`/`alloc::fmt`.

## Risks

- `format` is unavailable under `no_global_oom_handling`; users still have `core::fmt` streaming support but not heap allocation into `String`.
- The `expect` message is only valid if the destination is `String`; errors from user formatter implementations are considered misuse unless they propagate a real sink error.
- Estimated capacity is an optimization hint, not a correctness guarantee; incorrect estimates affect allocation behavior rather than output correctness.
- The documentation is part of the public contract. Changes to grammar, trait mapping, or examples need to stay synchronized with compiler format-string parsing and `core::fmt`.

## Test/Build Signals

- Doctests in the module documentation exercise common formatting syntax, macro use, precision behavior, and trait implementations.
- Build signals include successful compilation of the re-exports against `core::fmt` and cfg coverage for `not(no_global_oom_handling)`.
- Behavioral coverage comes indirectly through `format!` doctests and any tests that assert `fmt::format(format_args!(...))` output.
