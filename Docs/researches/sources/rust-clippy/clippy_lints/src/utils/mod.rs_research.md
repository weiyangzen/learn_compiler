# Research: sources/rust-clippy/clippy_lints/src/utils/mod.rs

## Purpose

`utils/mod.rs` declares the utility submodules used by `clippy_lints`: attribute collection, author skeleton generation, HIR dumping, and format-argument collection.

## Important APIs and Data Structures

- Public modules: `attr_collector`, `author`, `dump_hir`, and `format_args_collector`.
- The file itself contains no functions, types, or lint declarations.

## Control Flow

There is no runtime control flow in this module. Its only behavior is compile-time module inclusion.

## Dependencies

The module depends on the corresponding sibling files existing and compiling. Downstream code imports utility passes through these public module declarations.

## Integration Points

It is the namespace entry point for utility passes in the Clippy lint crate. Registration code elsewhere can refer to `utils::attr_collector`, `utils::author`, `utils::dump_hir`, or `utils::format_args_collector`.

## Risks

Removing or renaming an export would break callers even though this file is small. Adding modules here without registration elsewhere may compile but have no effect.

## Test and Build Signals

The primary signal is crate compilation. Module-level tests are unnecessary; integration is validated when utility passes can be imported and registered by the surrounding lint infrastructure.
