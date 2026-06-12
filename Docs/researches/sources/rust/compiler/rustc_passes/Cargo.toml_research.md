# Research: sources/rust/compiler/rustc_passes/Cargo.toml

## Purpose
This manifest defines the `rustc_passes` compiler crate. The crate hosts several analysis and validation passes that run over HIR and type context data, including the ABI, attribute, and export checks covered by this work item.

## Important APIs/Data Structures
- Package metadata declares `name = "rustc_passes"`, `version = "0.0.0"`, and `edition = "2024"`.
- Local compiler dependencies include ABI, AST, attribute parsing, data structures, diagnostics, feature, HIR, middle, privacy, session, span, target, and trait selection crates.
- The external dependency is `tracing = "0.1"`.
- Tidy comments require alphabetical dependency ordering.

## Control Flow
The manifest has no runtime control flow. Cargo uses it to compile `rustc_passes` with access to HIR, type context, diagnostics, attribute parsing, target ABI, and trait-selection infrastructure needed by its validation passes.

## Dependencies
The dependency list matches the pass files' imports: `rustc_hir`, `rustc_middle`, `rustc_session`, `rustc_span`, and `rustc_errors` are core across checks; `rustc_abi` and `rustc_target` support ABI/export logic; `rustc_attr_parsing` supports parsed attributes; `rustc_trait_selection` supports proc-macro signature validation in attribute checking.

## Integration Points
`rustc_passes` is a compiler-internal crate linked into the larger rustc pipeline. Its `provide` functions register query providers, while pass modules consume data from the compiler query system and emit diagnostics.

## Risks
Because this crate sits in the compiler pipeline, dependency changes can increase coupling or introduce query-cycle risks. The manifest is tidy-sensitive. The broad dependency surface also means edition or API changes in upstream compiler crates can break many pass modules at once.

## Test/Build Signals
Successful workspace compilation confirms that all local path dependencies resolve and that pass modules compile against current compiler APIs. Pass behavior is normally validated through compiler UI tests and query-provider integration tests rather than manifest-specific tests.
