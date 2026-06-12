# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/mir/eval.rs

## Purpose

`eval.rs` provides rust-analyzer's MIR interpreter for const evaluation. It executes MIR bodies in a byte-addressed abstract runtime, produces `Allocation` values, captures interpreter stdout/stderr, and supports enough Rust semantics to evaluate constants, statics, enum discriminants, closures, function calls, casts, aggregates, drop glue, and selected pointer/unsizing behavior.

## Important APIs and Data Structures

- `interpret_mir` is the public entry point. It creates an `Evaluator`, executes a `MirBody`, converts the return bytes into an `Allocation`, and builds a memory map for reachable allocations and vtables.
- `Evaluator` is the interpreter state: database handles, target layout, stack and heap byte vectors, call stack, static cache, vtable map, TLS state, deterministic RNG, output buffers, layout/type caches, function lookup caches, execution limits, memory limits, and inference context.
- `Address`, `Interval`, `IntervalAndTy`, and `IntervalOrOwned` represent abstract pointers, byte ranges, typed byte ranges, and values that are either owned bytes or borrowed memory intervals.
- `VTableMap` interns function/vtable target types into nonzero integer ids that can be stored in pointer-sized bytes and recovered later.
- `MirEvalError` is the interpreter error model, with variants for const-eval errors, MIR lowering errors, layout errors, unsupported operations, panic, UB, stack/limit failures, invalid vtables, unsized types, and annotated call stacks.
- `Locals` stores the current body's local-to-interval map and `DropFlags`, which track places needing drop.
- `MirOutput` exposes captured stdout and stderr as lossy strings.
- Helper macros `from_bytes!` and `not_supported!` centralize endian decoding and unsupported-operation exits.

## Control Flow

The public `interpret_mir` validates host/target pointer-size compatibility, calls `Evaluator::interpret_mir`, reads the return interval, builds a `ComplexMemoryMap`, installs any vtable map, and returns an `Allocation` plus captured output.

`Evaluator::interpret_mir` allocates locals on the interpreter stack, fills argument locals, then runs a MIR basic-block loop. Statement assignments evaluate an `Rvalue`, copy bytes into the destination place, and update drop flags. Terminators handle gotos, calls, switches, returns, drops, and unreachable blocks. Calls either execute immediately or push a new `StackFrame` for tailing into another MIR body. Errors are wrapped with function/closure span stack information.

`eval_rvalue` implements MIR value construction: operands, references and metadata, length reads, unary and checked binary operations, discriminants, repeats, box allocation, aggregates, casts, pointer coercions, and unsizing. `eval_operand` resolves copies/moves, statics, constants, and stored allocations into memory intervals.

Place evaluation walks projections in `place_addr_and_ty_and_metadata`, updating address, projected type, and unsized metadata for deref, indexing, fields, closure fields, subslices, and opaque casts. Layout and projected-type lookups are cached.

Function dispatch flows through `exec_fn_def`, `exec_fn_with_args`, `get_mir_or_dyn_index`, `exec_looked_up_function`, `exec_fn_trait`, `exec_fn_pointer`, and `exec_closure`. The evaluator first asks `shim.rs` whether a call is special, then resolves impl methods, dynamic receivers, closures, constructor calls, and callable traits.

Memory operations use `read_memory`, `write_memory_using_ref`, `write_memory`, `copy_from_interval`, and `heap_allocate` over separate stack and heap vectors. `create_memory_map` recursively records allocations reachable from references, arrays, tuples, structs, enums, and normalized projection aliases. `patch_addresses` remaps addresses and function pointer/vtable ids when rehydrating stored allocations.

Drop handling checks `Drop_drop`, runs user drop glue if available, then recursively drops struct fields unless `ManuallyDrop` applies. Statics are lazily const-evaluated and cached behind heap-stored pointer slots.

## Dependencies

The evaluator depends on rust-analyzer database traits and MIR structures, including `HirDatabase`, `MirBody`, `Rvalue`, `TerminatorKind`, `ProjectionElem`, and allocation/memory-map types. It uses `hir_def` signatures, lang items, layouts, resolvers, ADT metadata, and source maps. Type and trait operations use the next-solver interner, inference context, `ParamEnvAndCrate`, generic args, consts, value trees, and obligations. Layout comes from `layout_of_ty` and `rustc_abi`. Floating-point support uses `rustc_apfloat` for f16/f128 and native f32/f64. Special function handling is delegated to the sibling `shim` module.

## Integration Points

This file is the execution backend for const-eval database queries such as constant, static, anonymous-const, and discriminant evaluation. It integrates with MIR lowering through `db.monomorphized_mir_body` and `db.monomorphized_mir_body_for_closure`, with method resolution through `lookup_impl_method` and `lookup_impl_const`, with diagnostics through `MirEvalError::pretty_print`, and with debug rendering through `render_const_using_debug_impl`. The vtable map is shared with allocation memory maps so interpreted function pointers and dyn metadata can survive as serialized const data.

## Risks

The interpreter is intentionally partial. Many MIR forms and Rust semantics return `NotSupported`, including several casts, deinit/copy-for-deref, some unsizing cases, unsupported const value trees, and non-host pointer-size targets. Several behaviors are approximations: pointer arithmetic is byte/id based, atomics and externs are shimmed elsewhere, `assert_placeholder_ty_is_unused` treats placeholder layouts as zero-sized, stack frames are not always truncated because const promotion is unsupported, and drop glue does not fully model all enum/unsized cases. Byte-level memory copying has to preserve layout padding, enum tags, fat pointer metadata, and address patching; mistakes can surface as invalid consts or UB-like errors. Execution, recursion, and memory limits protect rust-analyzer from nontermination and excessive allocation.

## Test and Build Signals

Build signals include successful `hir-ty` compilation with MIR, next-solver, layout, and consteval APIs in sync. Runtime tests should cover simple scalar consts, references and slices, strings, arrays, tuples, structs, enums with direct and niche tags, static reuse, closures and fn traits, dynamic dispatch through vtables, pointer casts and unsizing, panic reporting, drop glue, stdout/stderr shims, allocation memory-map serialization, and error stack formatting. Limit tests should exercise execution-limit, stack-depth, heap-memory, invalid-address, and unsupported-operation paths.
