# Research: sources/rust/src/tools/rust-analyzer/crates/query-group-macro/tests/supertrait.rs

## Purpose
This compile-time integration test ensures a query-group trait can extend an existing Salsa database trait and that invoke functions can call supertrait methods.

## Important APIs/Data Structures
`SourceDb` is a `#[salsa_macros::db]` trait with `file_text`. `RootDb` is a generated query-group trait extending `SourceDb` and adding `parse`.

## Control Flow
The `parse` invoke function calls `db.file_text(id)` through a `&dyn RootDb`. The file has no runtime test; successful compilation proves the supertrait is available through the generated trait object and blanket impl.

## Dependencies
It depends on `query_group_macro`, `salsa`, and `salsa-macros`.

## Integration Points
The test targets the `supertraits` value captured in `lib.rs` and reused as the blanket implementation bound. It also checks trait-object method resolution through generated query traits.

## Risks
The lack of runtime assertions means it only tests type compatibility. It does not check interactions with generated input data or setter methods.

## Test/Build Signals
Successful compilation signals that supertraits survive macro rewriting and generated impl bounds remain valid.
