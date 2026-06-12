# Research: sources/rust/tests/ui/diagnostic_namespace/auxiliary/bad_on_unimplemented.rs

## Purpose
Exercises parsing, validation, and namespace behavior for `#[diagnostic::...]` attributes.

## Important APIs/Data Structures
Primary Rust items: `trait MissingAttr`, `trait DuplicateAttr`, `trait NotMetaList`, `trait Empty`, `trait WrongDelim`, `trait BadFormatter`, `trait NoImplicitArgs`, `trait MissingArg`, `trait BadArg`. Important attributes: `#[diagnostic::on_unimplemented(aa = "broken")]`, `#[diagnostic::on_unimplemented(label = "a", label = "b")]`, `#[diagnostic::on_unimplemented = "broken"]`, `#[diagnostic::on_unimplemented]`, `#[diagnostic::on_unimplemented {}]`, `#[diagnostic::on_unimplemented(label = "{A:.3}")]`, `#[diagnostic::on_unimplemented(label = "test {}")]`, `#[diagnostic::on_unimplemented(label = "{missing}")]`, `#[diagnostic::on_unimplemented(label = "{_}")]`.

## Control Flow
diagnostic attributes are parsed before trait solving, borrow checking, or macro diagnostics consume them.

## Dependencies
This auxiliary source is consumed by sibling UI tests rather than acting as the primary diagnostic assertion file.

## Integration Points
This source is part of the Rust `tests/ui` compiletest suite. Its integration contract is the combination of the `.rs` source, any `//@` directives, any auxiliary crate relationship, and the expected stdout/stderr artifacts maintained by compiletest for this path.

## Risks
Attribute parser changes may alter warning-vs-error behavior or accidentally accept malformed diagnostic metadata. The test depends on auxiliary crate build order and metadata being visible to the downstream test.

## Test/Build Signals
There are no inline `//~` diagnostic annotations in this source; success is inferred from compiletest directives or downstream use.
