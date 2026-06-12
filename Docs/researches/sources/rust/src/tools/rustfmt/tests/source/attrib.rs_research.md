# Research: sources/rust/src/tools/rustfmt/tests/source/attrib.rs

## Purpose
Rustfmt source fixture for `attrib` formatting behavior. It contains intentionally shaped Rust code used to verify formatter output for this syntax area.

## Important APIs/Data Structures
Visible Rust constructs include `foo`, `f2`, `f3`, `f4`, `f5`, `issue_1799`, `inner_attributes`, `attributes_on_statements`, `stmt_expr_attributes`, `issue3509`. These are fixture constructs rather than stable library APIs.

## Control Flow
The rustfmt test harness reads this source, applies the relevant default or named configuration, formats it, and compares the result to the target fixture or idempotence expectation.

## Dependencies
Depends on rustfmt parser/rewrite support for the syntax present in the file and sometimes on paired config or module files nearby.

## Integration Points
Integrates with `src/test/mod.rs` source/target comparison, idempotence, and coverage test paths.

## Risks
Manual beautification can erase the edge case. Formatter changes may require synchronized expected-output updates, and comments/attributes can be sensitive to span preservation.

## Test/Build Signals
Signal is exact match against expected rustfmt output and continued idempotence after reformatting.
