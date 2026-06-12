# Research: sources/rust-clippy/clippy_lints/src/legacy_numeric_constants.rs

## Purpose
`legacy_numeric_constants.rs` implements `LEGACY_NUMERIC_CONSTANTS`. It replaces legacy module constants and methods such as `std::f32::EPSILON` and `<integer>::max_value()` with associated constants like `f32::EPSILON` and `i32::MAX`.

## Important APIs/data structures
`LegacyNumericConstants` stores `msrv`. Helpers classify legacy integer modules, numeric constants, canonical associated-constant-looking paths, and legacy integer methods using diagnostic item symbols.

## Control flow
`check_item` handles `use` imports of legacy integer modules or constants. It skips external macros, checks the MSRV for numeric associated constants, and emits import-removal help tailored to glob, single, or underscore imports. `check_expr` handles path expressions resolving to legacy constants and zero-argument type-relative calls resolving to legacy integer methods. It skips canonical-looking paths that only need import removal, macro/proc-macro code, and MSRV-incompatible contexts, then suggests the associated constant path.

## Dependencies
The lint depends on HIR item/use/path/call nodes, diagnostic item names for many numeric constants, MSRV utilities, source text extraction, proc-macro filters, and diagnostics.

## Integration points
`lib.rs` registers `LegacyNumericConstants::new(conf)` as a late pass. It relies on standard library diagnostic naming rather than string-only path matching.

## Risks
The diagnostic-item symbol list must stay current. Method suggestions derive the constant name from the first three characters of method names like `max_value` and `min_value`, which is concise but specialized. Import diagnostics avoid canonical-looking expression rewrites to reduce duplicate messages.

## Test/build signals
Tests should cover integer and float constants, legacy imports, glob imports, underscore imports, `max_value`/`min_value`, MSRV gating, macro/proc-macro exclusions, and canonical paths after imports. Build risks include diagnostic symbol changes.
