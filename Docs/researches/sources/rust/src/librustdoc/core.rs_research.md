# Research: sources/rust/src/librustdoc/core.rs

## Purpose
This file is the central rustdoc compiler-driver bridge. It defines `DocContext`, creates diagnostics and compiler configuration, runs rustc analysis needed by rustdoc, invokes cleaning and passes, builds the format cache, and emits otherwise-suppressed name-resolution errors before type checking can ICE.

## Important APIs/data structures
- `DocContext<'tcx>` carries `TyCtxt`, current `ParamEnv`, external trait state, alias/impl-trait bookkeeping, synthetic impl state, auto traits, render cache, inlining state, output format, and coverage/private flags.
- `new_dcx` builds a `rustc_errors::DiagCtxt` for human or JSON output.
- `create_config` converts rustdoc `Options` and `RenderOptions` into `rustc_interface::Config`, with rustdoc-specific lint and query overrides.
- `run_global_ctxt` performs the main post-parse/type-context rustdoc pipeline and returns the cleaned crate, render options, cache, and macro expansions.
- `EmitIgnoredResolutionErrors` visits HIR bodies and emits `Res::Err` paths that rustdoc resolution may have ignored.
- `ImplTraitParam` keys synthetic `impl Trait` bounds either by `DefId` or parameter index.

## Control flow
`create_config` adds `cfg(doc)`, initializes rustdoc-visible lints, configures crate type, doc-link resolution scope, dep-info output, and query overrides that avoid normal late module lints and force resolution-error emission if body typeck occurs. `run_global_ctxt` extracts macro expansion data, performs selected well-formedness and lint checks without full `tcx.analysis`, creates `DocContext`, visits external crates, injects `Sized` trait documentation when available, cleans the crate, emits missing-crate-docs diagnostics, runs default passes conditionally, checks lint expectations, populates `Cache`, resolves ambiguous intra-doc links, aborts on errors, and returns render-ready data.

## Dependencies
This file depends on rustc driver/interface/session/errors/HIR/middle/lint internals, rustdoc `clean`, `passes`, `formats::cache::Cache`, intra-doc link collection, and HTML macro expansion. It re-exports rustc `Options` and `UnstableOptions` for neighboring modules.

## Integration points
It is called after CLI parsing and before rendering. `DocContext` is shared with cleaning, inlining, pass execution, cache construction, link collection, and coverage/private stripping logic. `create_config` is the rustdoc entry point into rustc. `run_global_ctxt` produces the core artifacts used by HTML/JSON format backends.

## Risks
The query overrides intentionally bypass large parts of rustc analysis; drift from rustc query expectations can trigger ICEs or missed diagnostics. The pass loop must preserve ordering because later passes and cache population assume previous link/visibility transformations. `DocContext` holds mutable shared state across cleaning and passes, so incorrect restoration of param envs, alias args, or impl-trait bounds can leak context between items.

## Test/build signals
Signals come from rustdoc UI tests, pass/link tests, missing-docs lints, JSON/html rendering tests, and compiler build failures when rustc internal config/query APIs change. The `EmitIgnoredResolutionErrors` path is specifically tied to regression coverage around unresolved paths in bodies.
