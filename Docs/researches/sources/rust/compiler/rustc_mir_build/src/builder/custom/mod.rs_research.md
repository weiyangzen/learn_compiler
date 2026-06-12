# Research: sources/rust/compiler/rustc_mir_build/src/builder/custom/mod.rs

## Purpose
This file implements the framework for the unstable `custom_mir` attribute. It detects attribute settings during MIR building and constructs a MIR `Body` by parsing THIR generated from the `mir!` macro rather than using normal lowering.

## Important APIs/data structures
`build_custom_mir` is the entry point. It creates an empty `Body<'tcx>` with return local, initial block, outer source scope, argument count, and an `injection_phase`. `parse_attribute` converts HIR attribute dialect/phase pairs to `MirPhase`. `ParseCtxt` holds `TyCtxt`, typing environment, THIR, source scope, mutable body, and maps from THIR local variables to MIR locals and basic blocks. `ParseError` carries span, found item description, and expected description. `PResult<T>` aliases parse results.

## Control flow
`build_custom_mir` initializes the body in `MirPhase::Built`, pushes local `0` for the return value, pushes block `0`, and records source-scope data with the lint root. It computes `body.injection_phase` from the attribute, builds a `ParseCtxt`, then calls `parse_args` and `parse_body` inside a `try` block. Parse failures become fatal diagnostics at the offending span. Successful parsing returns the constructed body.

`parse_attribute` defaults missing dialect to built MIR, maps analysis and runtime dialects to the requested phase, and treats invalid combinations as already caught by attribute checking or as compiler bugs.

## Dependencies
The file depends on THIR, MIR body/basic-block/local declarations, HIR attributes and IDs, `TyCtxt`, source spans, `FxHashMap`, `IndexVec`, and the local `parse` submodule for actual syntax parsing.

## Integration points
`build_mir` can branch here when `#[custom_mir]` is present. The resulting body uses `injection_phase` so later MIR pipeline components can skip earlier passes via `body.should_skip()`.

## Risks
The parser must keep the macro-expanded THIR contract synchronized with custom MIR syntax. Invalid dialect/phase pairs are assumed to be rejected earlier. Source scopes, locals, and blocks are manually initialized, so omissions can break MIR validation or later passes.

## Test/build signals
Relevant tests include custom MIR attribute parsing, injected MIR phase skipping, malformed `mir!` syntax diagnostics, argument/local/block mapping, MIR validation of custom bodies, and phase-specific pass-manager behavior.
