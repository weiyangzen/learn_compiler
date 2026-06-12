# Research: sources/rust/src/librustdoc/clean/cfg/tests.rs

## Purpose
This file unit-tests the cfg representation and rendering logic in `clean/cfg.rs`. It verifies boolean combination, negation, display strings, and simplification behavior.

## Important APIs/data structures
Helper constructors build `Cfg` and `CfgEntry` values: `word_cfg`, `name_value_cfg`, `cfg_all`, `cfg_any`, `cfg_not`, `cfg_true`, and `cfg_false`. Tests use `thin_vec!`, `Symbol::intern`, `DUMMY_SP`, and `create_default_session_globals_then` to provide compiler session globals.

## Control flow
Each test creates cfg values, applies operators or rendering methods, and asserts exact results. `test_cfg_not`, `test_cfg_and`, and `test_cfg_or` cover algebraic behavior and duplicate elimination. `test_render_short_html` and `test_render_long_html` assert human-readable text and HTML. `test_simplify_with` checks removal of requirements already implied by an assumed cfg.

## Dependencies
The tests depend on the parent module via `super::*`, rustc session globals, interned symbols, HIR `CfgEntry`, and `ThinVec`. Because this module is under `#[cfg(test)]`, it is built only during test runs.

## Integration points
These tests are the local safety net for `Cfg` operations used by rustdoc cleaning and rendering. Exact expected strings protect the HTML-facing cfg descriptions consumed by rustdoc output.

## Risks
String assertions are intentionally precise but can require broad updates for wording changes. Test-only `PartialEq` on `Cfg` is acceptable here, but production code must continue using span-insensitive equivalence. Missing coverage for `extract_cfg_from_attrs` means some auto-cfg state behavior is validated elsewhere or not directly here.

## Test/build signals
The signal is `cargo test` or bootstrap test execution for `librustdoc` unit tests. Failures point directly to changed cfg algebra, rendering labels, capitalization, punctuation, or simplification.
