# Research: sources/rust/src/tools/clippy/clippy_lints/src/format_impl.rs

## Purpose
Defines `PRINT_IN_FORMAT_IMPL` and `RECURSIVE_FORMAT_IMPL`, catching printing inside formatting trait impls and recursive use of `self` formatting.

## Important APIs/Data Structures
`FormatImpl` stores shared `FormatArgsStorage` and the currently active format trait impl. `FormatTraitNames` records the trait name and formatter parameter name. `FormatImplExpr` performs expression-level checks while inside a relevant impl.

## Control Flow
`check_impl_item` marks entry into `fmt` methods of `Debug` or `Display`; `check_impl_item_post` clears the state. For each expression, checks detect `self.to_string()` inside `Display`, `self` used as the same formatting trait inside format args, and print/eprint macros with suggestions to use write/writeln and the formatter parameter.

## Dependencies
Uses macro and format-args utilities, diagnostic names for print macros, HIR impl metadata, parent impl lookup, reference peeling, and format trait placeholders.

## Integration Points
Runs as a late pass with state spanning impl-item traversal. It integrates with rustc diagnostic trait names for `Debug` and `Display`.

## Risks
State assumes no nested Debug/Display impls. Recursive checks focus on direct `self`/ref-to-self usage and may miss more indirect recursion or intentionally recursive formatting.

## Test/Build Signals
Tests should cover `Display`/`Debug` fmt methods, `self.to_string`, `write!(f, "{}", self)`, dereferenced self, print macro replacements, formatter parameter names, and non-format impls.
