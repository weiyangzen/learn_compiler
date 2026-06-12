# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/tests/slow-tests/cli.rs

## Purpose
This slow-test file validates rust-analyzer CLI LSIF output for macro-generated constants. It preserves a token mapping behavior used by downstream tooling.

## Important APIs and Data Structures
The test uses `Project::with_fixture`, `.root("foo")`, and `.run_lsif()` from the slow-test support harness. It uses `expect_test::expect` to compare a stable suffix of LSIF JSON lines.

## Control Flow
`lsif_contains_generated_constant` skips under `skip_slow_tests`, creates a package fixture with a macro that emits constants `REQ_001` and `REQ_002`, runs LSIF, strips unstable path-bearing entries before id 2, and compares the rest exactly.

## Dependencies
It depends on `expect-test`, `test_utils::skip_slow_tests`, and local `support::Project`. The fixture exercises macro expansion, hover, definitions, references, monikers, folding ranges, and package information.

## Integration Points
This is an integration point between the CLI LSIF command and rust-analyzer semantic/token mapping. The comment asks maintainers to notify Ferrocene/needy when changing the fixture because that external tool relies on the behavior.

## Risks
The expected LSIF stream is large and brittle to intentional LSIF schema or ordering changes. Only the first path-unstable entries are trimmed; other nondeterminism would fail the test.

## Test/Build Signals
The test itself is the signal: `cargo test -p rust-analyzer --test slow-tests lsif_contains_generated_constant` with slow tests enabled should pass and emit the expected LSIF suffix.
