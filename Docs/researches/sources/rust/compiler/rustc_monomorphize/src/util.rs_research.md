# Research: sources/rust/compiler/rustc_monomorphize/src/util.rs

## Purpose

`util.rs` contains a focused utility for dumping closure size profiling data used to evaluate RFC 2229 capture precision. It appends per-closure old/new layout sizes and source locations to a process-specific CSV file.

## Important APIs and Data Structures

- `dump_closure_profile(tcx, closure_instance)` is the only exported function.
- It reads `ClosureSizeProfileData { before_feature_tys, after_feature_tys }` from type-checking results.
- It uses `Instance` arguments, `TypingEnv::fully_monomorphized()`, `EarlyBinder`, and layout queries to compute concrete byte sizes.

## Control Flow

The function opens `closure_profile_<pid>.csv` in append/create mode. It finds the local closure definition, reads type-checking results, and returns without output if the closure has no `closure_size_eval` entry. When data exists, it instantiates and normalizes the before/after capture types using the closure instance arguments, asks `layout_of` for byte sizes, formats layout failures as text, computes source file and line information from the closure span, and appends one CSV row.

## Dependencies

The utility depends on standard file append APIs, `TyCtxt` queries for type checking, layout, spans, source maps, and type normalization, plus `rustc_middle::ty::ClosureSizeProfileData` and `Instance`.

## Integration Points

The function is called from monomorphization/codegen paths that have a concrete closure `Instance` and want profiling output. Its output file is created in the compiler invocation working directory and is shared by all closures in the same process.

## Risks

The CSV output is best-effort: file-open and write errors go to stderr rather than diagnostics. The rows are not escaped as full CSV, so source strings containing commas could complicate downstream parsing. Layout failures are serialized into the size columns, which keeps profiling alive but requires consumers to handle non-numeric values. The function assumes local closure instances via `expect_local()`.

## Test and Build Signals

Build signals are limited to successful compilation of monomorphize utilities. Runtime signals include creation/appending of `closure_profile_<pid>.csv`, rows for closures with `closure_size_eval`, sensible old/new byte sizes or explicit failure text, and source locations matching the closure span.
