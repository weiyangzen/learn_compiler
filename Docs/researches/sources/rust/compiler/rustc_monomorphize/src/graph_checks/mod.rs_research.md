# Research: sources/rust/compiler/rustc_monomorphize/src/graph_checks/mod.rs

## Purpose
This module coordinates checks that require the complete mono item graph rather than a single item. Currently it gates target-specific static-initializer cycle checking.

## Important APIs and Data Structures
`target_specific_checks` is the public-in-module entry point. It accepts `TyCtxt`, the collected mono item slice, and the collector `UsageMap`. The module declares `mod statics` and imports `check_static_initializers_are_acyclic`.

## Control Flow
`target_specific_checks` reads `tcx.sess.target.options.static_initializer_must_be_acyclic`. If the target requires acyclic static initializers, it calls the statics graph check; otherwise it returns without work.

## Dependencies
The module depends on `rustc_middle::mono::MonoItem`, `TyCtxt`, and `crate::collector::UsageMap`. Its implementation is deliberately small and delegates graph construction and SCC analysis to `statics.rs`.

## Integration Points
This module is called after mono item collection, when the complete set of mono items and usage edges is available. It separates target policy from the static graph implementation.

## Risks
If this gate is not called by the higher-level monomorphization flow, target-specific restrictions will not be enforced. If the target option is misconfigured, valid targets may reject cycles unnecessarily or invalid targets may accept unsupported static cycles.

## Test and Build Signals
Tests should cover targets with `static_initializer_must_be_acyclic` both enabled and disabled. Build signals include successful module resolution and diagnostics from `statics.rs` only on targets requiring the check.
