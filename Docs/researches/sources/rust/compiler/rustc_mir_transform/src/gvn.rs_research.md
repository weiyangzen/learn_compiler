# Research: sources/rust/compiler/rustc_mir_transform/src/gvn.rs

## Purpose
`gvn.rs` implements global value numbering for MIR at optimization level 2 and above. It symbolically represents values assigned to SSA locals, interns equivalent values, replaces redundant computations with existing dominating locals or constants, performs opportunistic rvalue simplifications, and removes storage markers for locals that become reused.

## Important APIs and Data Structures
- `GVN` is the `MirPass` entry point.
- `SsaLocals` identifies locals safe for value-number tracking, while `MaybeUninitializedLocals` supports safe storage-marker removal after reuse.
- `VnIndex` is the interned value identifier.
- `Value<'a, 'tcx>` represents symbolic values: opaque roots, arguments, constants, aggregates, unions, raw pointers, repeats, addresses, projections, discriminants, runtime checks, unary/binary ops, and casts.
- `ValueSet` interns `(Value, Ty)` pairs, with `insert_unique` for values that must not unify, such as opaques, addresses with provenance, and non-deterministic constants.
- `VnState` owns the interpreter context, local-to-value map, reverse value-to-local map, evaluated constants cache, dominators, reused-local set, and arena storage.
- `StorageRemover` rewrites moves from reused locals to copies and nops selected storage statements.
- `StorageChecker` decides which reused locals need storage markers removed because they may be uninitialized at a use.

## Control Flow
`run_pass` builds SSA information, clones dominators, constructs `VnState`, seeds SSA arguments as distinct argument values, then visits reachable blocks in reverse postorder. The visitor simplifies places, operands, assignments, rvalues, and call destinations. After value numbering, the pass optionally runs maybe-uninitialized dataflow to decide which reused locals need storage statements removed, then applies `StorageRemover`.

`VnState` computes symbolic values for reads and rvalues, tries to evaluate them with `InterpCx<DummyMachine>`, and rewrites MIR when it can express a value as a safe constant or as a dominating local/place. It performs targeted simplifications for projections, immutable-reference dereferences, repeated arrays, aggregates rebuilt from fields, pointer metadata, pointer casts, neutral/absorbing arithmetic, equality, discriminants, and casts/transmutes.

## Dependencies
The pass depends on MIR visitor infrastructure, dominator computation, `rustc_const_eval` interpretation APIs, layout and ABI information, hash tables, arena allocation, `itertools`, `smallvec`, and `crate::ssa`. It uses `intern_const_alloc_for_constprop`, `GlobalAlloc`, and provenance checks to avoid materializing constants that codegen cannot safely share.

## Integration Points
GVN consumes SSA facts from `ssa.rs` and emits ordinary MIR rewrites for later optimization and codegen. It is sensitive to inlining because constants and function-pointer allocations may cross codegen-unit boundaries after inlining; `may_have_provenance` prevents propagation of constants that may contain provenance. It preserves CFG while changing operands, rvalues, storage statements, and move/copy mode.

## Risks
The largest risks are unsound value merging across pointer provenance, lifetimes, mutation, or non-deterministic constants. The file explicitly assigns unique provenance to addresses, refuses to hash opaque values, treats some constants as non-deterministic, avoids leaking provenance-bearing constants, and only reuses locals whose assignments dominate the use. Other risks include layout-query cycles in coroutines, incorrect transmute simplification hiding backend niche assumptions, and removing storage markers too aggressively.

## Test and Build Signals
High-value tests are MIR-opt diffs for redundant arithmetic, aggregate copy reconstruction, repeated arrays, pointer metadata, casts, immutable dereferences, discriminants, constants through statics/slices, and storage-marker removal. Regression tests should include non-deterministic valtree allocations and provenance-bearing constants. Compiler validation and Miri-like semantic checks are important because many failures would be miscompilations rather than syntax errors.
