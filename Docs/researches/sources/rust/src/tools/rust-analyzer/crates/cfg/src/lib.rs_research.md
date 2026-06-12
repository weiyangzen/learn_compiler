# Research: sources/rust/src/tools/rust-analyzer/crates/cfg/src/lib.rs

## Purpose
This is the public root of the `cfg` crate. It exposes cfg predicate parsing/evaluation types, configuration option storage, diffs for enabling/disabling atoms, inactive explanations, and hashable cfg snapshots.

## Important APIs/Data Structures
Public exports are `CfgAtom`, `CfgExpr`, and `DnfExpr`. Local public types include `CfgOptions`, `CfgDiff`, `InactiveReason`, and `HashableCfgOptions`. `CfgOptions` stores enabled atoms in an `FxHashSet` and defaults to the built-in `true` atom.

## Control Flow
`CfgOptions::check` delegates expression evaluation to `CfgExpr::fold`. Insert operations reject attempts to insert built-in `true` or `false`. `apply_diff` enables and disables atoms while protecting those built-ins. `CfgDiff::new` sorts, deduplicates, and removes atoms present in both enable and disable lists. Formatting implementations produce stable user-facing text.

## Dependencies
The file depends on local `cfg_expr` and `dnf` modules, `rustc_hash::FxHashSet`, `intern::{Symbol, sym}`, `tracing` for invalid built-in mutations, and standard formatting traits.

## Integration Points
`base-db` stores `CfgOptions` in crate inputs and uses `HashableCfgOptions` for duplicate-root crate disambiguation. Higher-level diagnostics use `InactiveReason` and `CfgDiff` display output for inactive code explanations and enable hints.

## Risks
`CfgOptions` intentionally allows multiple key-value values for one key; callers must not treat keys as unique. Built-in `true` and `false` are protected by logging and early return, so incorrect attempts do not panic but may hide caller bugs. Display logic must stay deterministic for stable diagnostics and tests.

## Test/Build Signals
The companion `tests.rs` file exercises parsing, DNF, inactive reasons, and enable hints. `cargo test -p cfg` is the main validation signal.
