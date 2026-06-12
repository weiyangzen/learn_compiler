# Research: sources/rust/library/stdarch/josh-sync.toml

## Purpose
Records the subtree synchronization origin for `library/stdarch`, pointing Josh-based tooling at `rust-lang/stdarch` and the in-tree path `library/stdarch`.

## Important APIs/data structures
The file is a three-key TOML configuration: `org`, `repo`, and `path`. There are no runtime APIs.

## Control flow
No executable flow exists. Sync automation reads these values to map this Rust repository subtree to its upstream stdarch repository.

## Dependencies
Depends on external Josh sync tooling understanding this schema and on the upstream repository name remaining stable.

## Integration points
Integrates with repository maintenance workflows that split or merge stdarch changes between rust-lang/rust and rust-lang/stdarch.

## Risks
Incorrect coordinates would send synchronization to the wrong repository or path. The small size makes drift easy to miss in code review.

## Test/build signals
No Cargo build signal. Validation is operational: sync jobs should resolve `rust-lang/stdarch` and the `library/stdarch` path.
