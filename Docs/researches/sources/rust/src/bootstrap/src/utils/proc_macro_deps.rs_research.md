# Research: sources/rust/src/bootstrap/src/utils/proc_macro_deps.rs

## Purpose
`proc_macro_deps.rs` contains the generated allow/list of direct and indirect in-tree proc-macro crate dependencies. It supports tidy or bootstrap checks concerned with proc-macro dependency tracking.

## Important APIs and Data Structures
The file exposes one static item: `CRATES: &[&str]`. The entries are crate names sorted between `tidy-alphabetical-start` and `tidy-alphabetical-end` comments. A header comment says not to edit manually and to use `./x.py test tidy --bless`.

## Control Flow
There is no runtime control flow. Consumers iterate or compare against `CRATES` as static data.

## Dependencies
The file has no imports. Its dependencies are procedural: it must stay synchronized with the dependency graph generated or blessed by tidy.

## Integration Points
This list integrates with bootstrap or tidy logic that needs a known set of proc-macro-related dependencies without recomputing it manually at each use. The alphabetical markers provide an integration point for tidy's sorting validation.

## Risks
Manual edits can desynchronize the list from actual crate metadata. Missing entries can cause dependency checks to fail or under-report proc-macro impact. Extra stale entries can hide dependency cleanup opportunities. The list is static, so it must be regenerated when dependency graphs change.

## Test and Build Signals
The file itself has no tests. The expected signal is `./x.py test tidy --bless` updating it and tidy tests validating ordering and content. Build failures would normally come from consumers expecting a crate to be present or absent.
