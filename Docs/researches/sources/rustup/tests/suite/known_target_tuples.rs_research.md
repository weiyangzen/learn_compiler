# Research: sources/rustup/tests/suite/known_target_tuples.rs

## Purpose
This generator-style test keeps `src/dist/target_tuple/known.rs` synchronized with the target triples provided by the `platforms` crate. It derives unique architecture, OS, and environment lists from `Platform::ALL`.

## Important APIs/data structures
The main data structures are three `BTreeSet`s for deterministic `archs`, `oses`, and `envs`. `parse_target_tuple` returns `(&str, &str, &str)` and embeds rustup-specific tuple parsing rules for two-, three-, and four-part target triples.

## Control flow
The test reads the existing generated Rust source, computes expected static arrays, compares strings, and if different writes the new contents through a temporary file before panicking to notify the developer.

## Dependencies
It depends on `platforms::Platform`, `tempfile::NamedTempFile`, and standard filesystem/string formatting APIs.

## Integration points
The output file feeds rustup's target tuple classification code. The parsing model encodes assumptions shared with `src/dist/target_tuple`.

## Risks
Tuple parsing is intentionally heuristic; unusual triples can be split incorrectly if they do not match the documented cases. The test mutates generated source as a side effect, so CI or developer workflows must account for that behavior.

## Test/build signals
Passing means `known.rs` is current. Failure with the "outdated generated code" panic means the test has updated the generated file and the result should be reviewed.
