# Research: sources/rust/compiler/rustc_target/src/tests.rs

## Purpose
Contains focused unit tests for target JSON parsing and serialization behavior in `rustc_target`.

## Important APIs/Data Structures
The tests use `Target::from_json` and `ToJson` serialization. `report_unused_fields` feeds a JSON target containing an unknown `code-mode` field and expects parsing to fail. `custom_arch_propagates_from_json` verifies that a custom string architecture round-trips through `Arch::Other`-style handling and JSON serialization.

## Control Flow
Each `#[test]` constructs an inline JSON string. The unused-field test asserts `Target::from_json` returns `Err`. The custom-arch test creates a rustc span session, parses the JSON, verifies there are no warnings, checks `target.arch.desc()`, serializes back to JSON, and asserts the `arch` field is preserved.

## Dependencies
Depends on `crate::spec::Target`, `crate::json::ToJson`, and `rustc_span::create_session_if_not_set_then` for session-dependent warning infrastructure.

## Integration Points
These tests protect custom target JSON support, which is used by `--target path/to/spec.json`, target spec generation, and external target authors. They also verify strict unknown-field rejection for target specs.

## Risks
If target JSON schema evolves, strict unused-field rejection must be updated intentionally. The custom arch test ensures non-built-in arch strings are not normalized away; breaking that would affect downstream custom targets.

## Test/Build Signals
Run as part of the `rustc_target` crate test suite. Failures indicate target JSON compatibility regressions or session/warning behavior changes.
