# Research: sources/rust-clippy/clippy_lints/src/format_impl.rs

## Purpose

`format_impl.rs` implements lints for suspicious code inside `fmt::Debug` and `fmt::Display` implementations: printing to stdout/stderr and recursively formatting `self` with the same formatting trait.

## Important APIs/Data Structures

The pass is `FormatImpl`, which stores shared `FormatArgsStorage` and an optional `FormatTraitNames` describing the currently visited `fmt` method. `FormatImplExpr` performs expression-level checks. The main lints are `PRINT_IN_FORMAT_IMPL` and `RECURSIVE_FORMAT_IMPL`.

## Control Flow

`check_impl_item` records when traversal enters a `fmt` method of `Debug` or `Display`; `check_impl_item_post` clears that state on exit. While inside such an implementation, each expression is inspected for `self.to_string()` in `Display`, format-macro arguments that use `self` with the same trait, and `print!`/`println!`/`eprint!`/`eprintln!` macros that should target the formatter.

## Dependencies

The file depends on `FormatArgsStorage`, format macro detection, `find_format_arg_expr`, HIR impl and expression nodes, diagnostic item symbols, parent impl lookup, and helper APIs such as `peel_ref_operators` and `MaybeDef`.

## Integration Points

It integrates with Clippy's late lint traversal and with the shared format-argument parser used by other format lints. It also relies on rustc diagnostic names for format traits and print macros to avoid textual path matching.

## Risks

The main risks are tracking nested traversal state correctly and avoiding false positives for expressions that are not in the relevant `fmt` method. The recursion check only covers direct `self` usage or `self.to_string()` patterns visible in format arguments, so indirect recursion through helper methods can remain undetected.

## Test/Build Signals

Test signals should cover `Debug` and `Display` impls, direct and dereferenced `self`, all print macro variants, formatter argument name suggestions, non-format trait impls, nested macros, and cases where the format argument uses a different trait.
