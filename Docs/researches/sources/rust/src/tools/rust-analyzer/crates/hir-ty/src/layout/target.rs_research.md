# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/layout/target.rs

## Purpose
This file turns crate target metadata into a parsed `TargetDataLayout` used by layout computation. It is the bridge between workspace target loading and `rustc_abi`'s data-layout model.

## Important APIs/data structures
- `target_data_layout_query` is a tracked salsa query returning `Result<TargetDataLayout, TargetLoadError>` by reference.
- It parses `krate.workspace_data(db).target.data_layout` with address space zero.
- It converts `TargetDataLayoutError` variants into user-readable `TargetLoadError` strings.

## Control flow
The query inspects the crate's loaded target. If the target itself failed to load, the target error is cloned and returned. If it loaded, the LLVM data-layout string is parsed. A successful parse returns the `TargetDataLayout`; parse errors are matched by variant and formatted with cause-specific messages for address spaces, bits, alignments, endian/pointer inconsistencies, and unknown pointer specs.

## Dependencies
The file depends on `base_db::{Crate, target::TargetLoadError}`, `hir_def::layout::TargetDataLayout`, `rustc_abi::{AddressSpace, AlignFromBytesError, TargetDataLayoutError}`, and `HirDatabase`.

## Integration points
`layout.rs` and `layout/adt.rs` call `db.target_data_layout(krate)` before computing type or ADT layouts. The layout tests synthesize a `target_data_layout` fixture line from the current rustc target, which feeds this query through the test database.

## Risks
Any malformed or inconsistent target specification prevents all dependent layout queries from succeeding. Formatting errors manually mirrors `rustc_abi` variants, so future upstream enum changes require maintenance. The query always parses with `AddressSpace::ZERO`, which matches current usage but is an assumption baked into layout computation.

## Test/build signals
There are no direct tests in the file. Layout tests indirectly exercise the successful parse path, and build failures would catch drift in `TargetDataLayoutError` variant names or fields.
