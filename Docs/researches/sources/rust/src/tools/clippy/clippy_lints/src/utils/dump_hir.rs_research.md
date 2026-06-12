# Research: sources/rust/src/tools/clippy/clippy_lints/src/utils/dump_hir.rs

## Purpose
This utility implements `DumpHir`, a developer pass that prints `{:#?}` debug representations for HIR nodes marked with `#[clippy::dump]`.

## Important APIs/Data Structures
- `DumpHir` is a no-lint late pass declared with `declare_lint_pass!`.
- `has_attr` checks for the built-in `dump` attribute on a HIR node.

## Control Flow
The pass checks items, expressions, statements, trait items, and impl items. Statement checking avoids double-printing expression statements whose inner expression already has the dump attribute. When `has_attr` returns true, the node is printed to stdout.

## Dependencies
It uses Clippy built-in attribute lookup, symbol constants, rustc HIR node types, late lint pass APIs, and stdout printing.

## Integration Points
This is developer infrastructure, not a user-facing lint. It plugs into the Clippy lint pass system with an empty lint set and is activated by source attributes.

## Risks
Output stability depends on rustc debug formatting and HIR structure. It should not be used for stable diagnostics or machine-readable output.

## Test/Build Signals
Tests should cover dump attributes on items, expressions, statements, trait items, and impl items. Build signals involve HIR debug or visitor hook changes.
