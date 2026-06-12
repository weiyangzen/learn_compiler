# Research: sources/rust/compiler/rustc_codegen_gcc/src/builder.rs

## Purpose

`builder.rs` implements rustc's `BuilderMethods` and related backend traits for libgccjit. It lowers Rust SSA builder operations into GCC JIT blocks, expressions, locals, calls, memory operations, atomics, control flow, casts, comparisons, vector helpers, exception-handling hooks, and static references.

## Important APIs/Data Structures

- `Builder<'a, 'gcc, 'tcx>` stores the `CodegenCx`, current `gccjit::Block`, optional source `Location`, and a local value counter.
- `Funclet = ()` is a placeholder for exception-handling funclets.
- Internal helpers include `function_call`, `function_ptr_call`, `check_call`, `check_ptr_call`, `check_store`, `compare_exchange`, `atomic_extremum`, `assign_to_var`, and `current_func`.
- `BuilderMethods` is the central trait implementation covering block creation, branches, returns, arithmetic, memory, casts, comparisons, calls, atomics, vector operations, and EH scaffolding.
- `ToGccComp` maps `IntPredicate` and `RealPredicate` to `gccjit::ComparisonOp`.
- `ToGccOrdering` maps Rust `AtomicOrdering` to GCC `__ATOMIC_*` integer constants.

## Control Flow

Builder creation sets `cx.current_func` from the current block and stores that block as mutable builder state. Branching methods directly terminate the current block, while methods that synthesize multi-block control flow, such as 128-bit switches, `select`, repeated operand writes, saturated float-to-int casts, non-native shifts, and atomic min/max loops, update `self.block` to the generated continuation block so rustc's later builder calls continue in the right place.

Calls are split by whether an `RValue` can be transmuted back to a known declared `Function`. Direct calls use `function_call`; pointer calls cast the pointer to the expected function pointer type, adjust LLVM intrinsic argument and return conventions through `crate::intrinsic::llvm`, and then call through the pointer. Non-void call results are assigned to locals because libgccjit requires used call results and because the backend wants stable evaluation points.

Memory operations cast opaque pointers back to typed pointers. Loads create aligned pointer types and assign dereferences into locals to avoid using an expression after block movement. Stores cast the destination to the stored value pointer type and use aligned or volatile qualified destination types. `memcpy`, `memmove`, and `memset` call GCC builtins, while atomics call GCC `__atomic_*` builtins with explicit ordering constants.

Exception handling has a richer implementation under `feature = "master"` using try/catch or try/finally and GCC EH builtins; non-master paths mostly emit direct calls or dummy landing-pad values. Several Windows-style funclet methods are placeholders.

## Dependencies

- `CodegenCx` supplies type caches, GCC context, ABI helpers, static lookup, integer helpers, and target/session access.
- `crate::int` methods provide integer arithmetic, shifts, comparisons, casts, overflow calls, and non-native 128-bit support.
- `crate::intrinsic::llvm` adjusts LLVM intrinsic calls and vector/intrinsic argument details.
- `rustc_codegen_ssa` traits define the lowering contract.
- `rustc_abi`, `rustc_middle`, and `rustc_target` provide layout, ABI, atomics, and target information.

## Integration Points

- The file is the primary implementation consumed by `MonoItemExt::define` and MIR lowering.
- `Builder` derefs to `CodegenCx`, so many codegen helpers can be called directly from builder methods.
- `StaticBuilderMethods::get_static` delegates to `CodegenCx::get_static`.
- Debug location support is fed by `debuginfo.rs` through `set_dbg_loc` and `clear_dbg_loc`.
- Function pointer metadata is shared with `CodegenCx::normal_function_addresses` and `function_address_names`.
- Atomic and memory operations rely on GCC builtins being present with the expected typed signatures.

## Risks

- Function values are identified through `unsafe transmute` between `RValue` and `Function`, which depends on backend representation assumptions.
- Many LLVM semantics are approximated: fast/algebraic float flags are not applied per operation, exact division poison is not modeled, metadata hooks are mostly no-ops, lifetime intrinsics are ignored, and `zext` is noted as not truly zero-extending in all cases.
- `ashr` currently calls the logical-shift helper, relying on signed type behavior and marked with a FIXME.
- `va_arg`, vector splat, reassociative vector reductions, and Windows funclet methods are unimplemented.
- Pointer casts from pointer to non-pointer are unimplemented in `pointercast`.
- Non-temporal memory flags assert rather than degrade.
- Fallback EH and non-master vector support are incomplete.
- Several paths use bitcasts to work around libgccjit type incompatibilities; these can become invalid in constant contexts or for vector conversions.

## Test/Build Signals

- MIR codegen tests should include branches, switches, calls, function pointers, invokes, panics, and entry wrappers.
- Arithmetic tests need signed/unsigned integer operations, bool immediates, float remainders, checked operations, saturated casts, and vector operations.
- Memory tests should cover aligned, unaligned, volatile, atomic, memcpy/memmove/memset, and repeated aggregate initialization.
- Atomic tests should include load/store, cmpxchg, RMW arithmetic/bitwise ops, min/max loops, fences, pointer-returning RMW, and varied orderings.
- Targets with and without `feature = "master"` and with/without native 128-bit integer support exercise very different paths.
