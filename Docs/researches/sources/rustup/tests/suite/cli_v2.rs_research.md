# Research: sources/rustup/tests/suite/cli_v2.rs

## Purpose
This file is the broad async integration-test suite for rustup command behavior against v2 distribution manifests. It exercises installing, updating, defaulting, overriding, removing, and running toolchains; target and component management; manifest corruption; unavailable components; auto-install policy; profile selection; downgrade behavior; and regressions such as rust-src naming.

## Important APIs/data structures
The tests center on `CliTestContext`, `Config`, and `Scenario` from `rustup::test`, plus `CROSS_ARCH1`, `CROSS_ARCH2`, `this_host_tuple`, and `create_hash`. `Manifest` and `TargetTuple` are used by `make_component_unavailable` to mutate mocked manifests. Assertions are expressed through the test harness fluent API: `expect`, `expect_with_env`, `with_stdout`, `with_stderr`, `without_stdout`, `without_stderr`, and `is_ok`/`is_err`.

## Control flow
Each `#[tokio::test]` creates an isolated scenario, invokes rustup or proxy commands, then checks command output and filesystem effects. Tests often advance the mocked distribution date, edit files in the mock dist or rustup home, and rerun commands to validate update paths.

## Dependencies
The file depends on tokio tests, snapbox snapshots, rustup test fixtures, raw filesystem utilities, temp directories, and distribution manifest parsing/serialization.

## Integration points
It validates the CLI surface against distribution installation, manifest loading, component availability, proxy resolution, override selection, update hashes, target metadata, and profile defaults. Because it calls commands through the harness, it covers multiple internal layers through public behavior.

## Risks
The suite is long and snapshot-heavy, so command wording changes can cause broad churn. It also mutates mock manifests and hashes directly; forgetting to recompute hashes makes failures look like checksum problems rather than availability problems. Some snippets in this copy show duplicated `.is_ok()` or duplicated snapshot text, which would be compile or expectation risks if not intentional in the current source state.

## Test/build signals
The primary signal is the rustup test suite running this module through `tests/test_bonanza.rs`. Successful execution demonstrates CLI compatibility for v2 manifests, update transitions, target/component operations, and expected error diagnostics.
