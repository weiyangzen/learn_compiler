# Research: sources/rust/src/tools/rustfmt/tests/source/array_comment.rs

## Purpose
Rustfmt source fixture for `array comment` formatting behavior. It contains intentionally shaped Rust code used to verify formatter output for this syntax area.

## Important APIs/Data Structures
Visible Rust constructs include expressions, comments, attributes, or module items used only as formatting inputs. These are fixture constructs rather than stable library APIs.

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
