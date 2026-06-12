# Research: sources/rust/src/tools/clippy/clippy_lints/src/legacy_numeric_constants.rs

## Purpose
This file implements `LEGACY_NUMERIC_CONSTANTS`, a style lint for legacy numeric modules, constants, and methods such as `std::f32::EPSILON` or `<integer>::max_value()`. It recommends associated constants like `f32::EPSILON` and `i32::MAX`.

## Important APIs/Data Structures
The pass is `LegacyNumericConstants`, configured by MSRV. Helpers classify diagnostic items as integer legacy modules, numeric legacy constants, and legacy integer methods. `is_numeric_const_path_canonical` avoids warning on paths that already look like primitive associated constants after an import.

## Control Flow
`check_item` detects `use` items importing legacy integer modules or numeric constants, gated by the numeric-associated-constants MSRV. It emits tailored help for glob imports, single imports, and underscore imports. `check_expr` detects path expressions resolving to legacy constants and zero-argument calls to legacy integer `min_value`/`max_value`; it builds associated-constant suggestions and suppresses macro/proc-macro cases.

## Dependencies
Dependencies include HIR item/expression/path forms, diagnostic item names, MSRV utilities, source text extraction, proc-macro filtering, and Clippy diagnostics with suggestions/help.

## Integration Points
`lib.rs` registers `LegacyNumericConstants::new(conf)` as a late pass. The lint is gated by `msrvs::NUMERIC_ASSOCIATED_CONSTANTS`, so project configuration directly affects whether diagnostics appear.

## Risks
The lint depends on rustc diagnostic names for all primitive legacy constants and methods. Suggestions for type-relative methods are maybe-incorrect because path text and imports can affect final resolution. Canonical-path suppression prevents duplicate diagnostics when an import already controls resolution.

## Test/Build Signals
Tests should cover constant paths, imports, glob imports, underscore imports, `max_value`/`min_value` calls, MSRV gating, canonical primitive paths, macro/proc-macro suppression, and float/integer constant coverage. Build signals are exhaustive symbol matching and successful diagnostic item lookup.
