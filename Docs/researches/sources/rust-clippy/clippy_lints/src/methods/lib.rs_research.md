# Research: sources/rust-clippy/clippy_lints/src/methods/lib.rs

## Purpose
`lib.rs` defines shared `SelfKind` matching logic for method receiver classification. The file is part of Clippy's `methods` lint area and reports through the local lint constant.

## Important APIs/Data Structures
Entry points: `matches`, `matches_value`. Notable helpers: `matches_ref`, `matches_none`, `description`. Local data structures: `SelfKind`.

## Control Flow
The control path starts from `matches`, `matches_value`, then layers guards for trait implementation checks. After the HIR and type predicates match, the file constructs snippets or multipart edits and emits the relevant lint. Recognizable control-flow behaviors in this source include: confirms the relevant standard trait relationship instead of relying on method names alone.

## Dependencies
Top-level dependencies come from `clippy_utils`, `rustc_hir`, `rustc_lint`, `rustc_middle`. The file relies on diagnostic symbols such as `Arc`, `AsMut`, `AsRef`, `Rc`. These imports connect the lint to rustc HIR/type data, Clippy helper utilities, and standard-library diagnostic item names.

## Integration Points
The methods dispatcher calls this checker when it has already recognized the surrounding method-chain shape for `lib`. Type integration is centered on `AsMut`, `AsRef`, preventing lookalike user methods from triggering most rewrites.

## Risks
Mutability and borrow interactions are a key risk for the suggested replacements.

## Test/Build Signals
UI tests should exercise both matching and nonmatching method chains, including custom methods with the same names where type guards should suppress the lint. Build signals are successful resolution of `clippy_utils`, `rustc_hir`, `rustc_lint`, `rustc_middle` and continued availability of the diagnostic symbols `Arc`, `AsMut`, `AsRef`, `Rc`.
