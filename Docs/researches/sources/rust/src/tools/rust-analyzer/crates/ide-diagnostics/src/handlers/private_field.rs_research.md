# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/private_field.rs

## Purpose
This handler reports reads, writes, and pattern uses of private fields. It can offer fixes that change the field visibility to `pub(crate)` when the defining crate is editable and visibility rules allow it.

## Important APIs/data structures
The main entry consumes `hir::PrivateField`. The reusable `field_is_private_fixes` function is also called by `no_such_field.rs`. It uses `hir::{EditionedFileId, FileRange, HasCrate, HasSource, Semantics}`, `RootDatabase`, `Assist`, `SourceChange`, `TextEdit`, syntax AST nodes for fields and visibility, and the shared `fix` helper.

## Control flow
`private_field` emits rustc hard error `E0616` at `d.expr_or_pat` and attaches fixes from `field_is_private_fixes`. The fix helper locates the field definition source, checks crate/editability relationships, computes the visibility insertion or replacement range, and builds a `pub(crate)` edit targeted at the use range.

## Dependencies
The handler depends on semantic source mapping for fields, crate ownership checks, original-file ranges, and syntax visibility nodes. It also depends on the diagnostics configuration indirectly through whether the diagnostic is invoked.

## Integration points
It is both a standalone privacy handler and a helper provider for `no_such_field` when HIR represents a bad record field as a private-field access. Its fixes are IDE assists with source changes in the definition file.

## Risks
Visibility edits can be wrong if source mapping points through generated code or a non-editable crate. The helper must avoid widening public API more than intended; it currently chooses `pub(crate)` rather than offering a menu of visibilities. Tests include many no-fix cases for external crates and already-public fields.

## Test/build signals
The test module uses diagnostic, fix, and no-fix helpers. Coverage includes tuple and record fields, field expressions, record patterns, same-module access, nested modules, crate-private visibility, external crates, enum variants, and cases where no visibility edit should be offered.
