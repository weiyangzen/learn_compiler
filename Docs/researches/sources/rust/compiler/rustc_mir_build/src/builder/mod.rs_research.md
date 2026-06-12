# Research: sources/rust/compiler/rustc_mir_build/src/builder/mod.rs

## Purpose
`builder/mod.rs` defines the central MIR builder context and the entry points that construct MIR bodies from THIR. It wires together function, const, static, closure, coroutine, argument-pattern, scope, debug-info, upvar, lint, and final body construction state used by the rest of `rustc_mir_build::builder`.

## Important APIs/Data Structures
- `build_mir_inner_impl()` is the query implementation path for building a `Body` for a local definition.
- `construct_fn()`, `construct_const()`, and `construct_error()` build MIR for functions, constants/statics/global asm, or error recovery bodies.
- `Builder` holds `tcx`, `infcx`, THIR, CFG, scope/drop state, source scopes, guard context, locals, user type annotations, upvars, debug info, coverage state, and lint caches.
- `BlockFrame` and `BlockContext` track whether expression lowering is inside statements, tail expressions, or subexpressions.
- `LocalsForNode`, `GuardFrame`, `GuardFrameLocal`, and `ForGuard` model the special split locals used for pattern bindings referenced in match guards.
- `CFG` owns the indexed list of basic blocks.
- `BlockAnd<T>`, `BlockAndExtension`, and `unpack!` package a current block together with a computed value to make CFG-threading explicit.
- `NeedsTemporary` records whether operand lowering may need a temporary.
- `CaptureMap` and `Capture` store closure/coroutine capture places and mutability.
- `parse_float_into_scalar()` and `parse_float_into_constval()` convert literal symbols into APFloat-backed scalar constants.

## Control Flow
`build_mir_inner_impl()` first ensures abstract const THIR and match/tail-call checks have run. If prerequisite checks or THIR construction fail, it returns `construct_error()`. Otherwise it dispatches to `construct_fn()` or `construct_const()` based on the THIR body type. It finishes by asserting the produced body has no unexpected free regions in locals, blocks, debug info, or yield type.

`construct_fn()` computes source spans, ABI, return type, coroutine metadata, and custom-MIR attributes. Normal functions create an inference context, instantiate `Builder::new()`, enter call-site and argument scopes, build argument patterns plus the body through `args_and_body()`, terminates the return block, builds drop trees, lints/removes uninhabited call returns, and calls `finish()`. `construct_const()` follows a shorter path: create a builder, lower the expression directly into the return place, add `Return`, build drops, lint, and finish. `construct_error()` creates a minimal body with local declarations for known input/output types and an unreachable start block.

`Builder::new()` initializes all shared state: overflow-check policy, parameter environment, region scope tree, CFG start block, outermost source scope, return local, maps, caches, and optional coverage builder. `args_and_body()` allocates locals for function parameters, inserts upvar metadata, schedules argument drops, optimizes simple binding parameters to reuse argument locals, delegates complex patterns to match lowering, enters any argument binding source scope, and finally lowers the body into the return place or emits `Unreachable` for special fake-body cases.

`finish()` creates the final `Body`, attaches coverage data, and asserts every basic block has a terminator. `lint_and_remove_uninhabited()` rewrites calls returning visibly uninhabited types by removing their return edge and optionally emits unreachable-code lints for functions whose own return type is inhabited.

## Dependencies
- HIR and definition metadata from `rustc_hir`, including body owners, attributes, function declarations, captures, and lint roots.
- THIR expressions, params, patterns, and body kinds from `rustc_middle::thir`.
- MIR body, CFG, locals, places, scopes, debug info, coroutine info, terminators, and constants from `rustc_middle::mir`.
- Type context, inference context, parameter environments, closure/coroutine args, scalar constants, and type visitation from `rustc_middle::ty` and `rustc_infer`.
- Scope/drop logic from `builder::scope`, expression lowering modules, custom MIR building, coverage collection, and error reporting.
- APFloat parsers for f16, f32, f64, and f128 literal conversion.

## Integration Points
- This module is the root that imports and coordinates submodules such as `block`, `cfg`, `coverageinfo`, `custom`, `expr`, `matches`, `misc`, and `scope`.
- Match lowering uses `Builder` fields and helper types from this file, especially `BlockAnd`, `LocalsForNode`, `GuardFrame`, and `ForGuard`.
- Expression lowering writes into `cfg`, `local_decls`, `source_scopes`, `var_debug_info`, and drop scopes maintained here.
- Closure capture handling fills `upvars` and debug info through `insert_upvar_arg()` and `closure_saved_names_of_captured_variables()`.
- Custom MIR attributes bypass normal construction by dispatching to `custom::build_custom_mir()`.
- Coverage builders are initialized here and finalized into `Body::coverage_info_hi`.

## Risks
- `Builder` is shared mutable state for all lowering modules; invariants around current source scope, block context, guard context, locals, and drop scopes must remain synchronized.
- Every CFG path must eventually receive a terminator; `finish()` catches this late but the source of the missing terminator may be in another lowering module.
- Argument pattern lowering reuses argument locals for simple bindings but delegates complex patterns to match lowering; mistakes can affect debug info, drop order, or move semantics at function entry.
- Guard-local splitting through `LocalsForNode::ForGuard` must match the guard binding logic in `matches/mod.rs`.
- Removing return edges for uninhabited call destinations affects later MIR checks and must respect module visibility of inhabitedness.
- Error bodies must be well-formed enough for later MIR passes despite earlier type errors.
- Float parsing asserts APFloat and Rust parser agreement for f32/f64, so parser divergence becomes an internal failure.

## Test/Build Signals
- Query-level build failures appear when THIR, match checking, tail-call checking, or MIR body construction fails.
- MIR validation and `finish()` expose missing terminators or malformed bodies.
- Function argument pattern tests, closure/coroutine capture tests, custom MIR tests, const/static body tests, and fake-body intrinsic paths exercise construction variants.
- Unreachable-code lint tests involving uninhabited return values exercise `lint_and_remove_uninhabited()`.
- Floating literal tests for f16, f32, f64, and f128 exercise the parser helpers.
