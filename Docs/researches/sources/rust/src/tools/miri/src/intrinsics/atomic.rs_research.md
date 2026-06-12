# Research: sources/rust/src/tools/miri/src/intrinsics/atomic.rs

## Purpose

`intrinsics/atomic.rs` emulates Rust atomic intrinsics after the `atomic_` prefix has been stripped. It translates intrinsic names and generic const orderings into Miri's atomic memory-model operations, then performs loads, stores, fences, exchanges, compare-exchanges, and read-modify-write operations through interpreter memory APIs.

## Important APIs/Data Structures

- `AtomicRmwOp` describes RMW operations as a MIR binary op with optional boolean negation, or signed/unsigned `Min` and `Max`.
- `EvalContextExt::emulate_atomic_intrinsic` is the public dispatcher used by `intrinsics/mod.rs`.
- Private `EvalContextPrivExt` methods implement `atomic_load`, `atomic_store`, `compiler_fence_intrinsic`, `atomic_fence_intrinsic`, `atomic_rmw_op`, `atomic_exchange`, and compare-exchange variants.
- Ordering adapters convert `rustc_middle::ty::AtomicOrdering` into `AtomicReadOrd`, `AtomicWriteOrd`, `AtomicRwOrd`, and `AtomicFenceOrd`.

## Control Flow

The dispatcher extracts ordering constants from generic arguments and maps the intrinsic suffix. Load/store/fence/exchange names call a direct helper. Compare-exchange names select strong or weak behavior. Bitwise and arithmetic RMW names construct `AtomicRmwOp::MirOp`, while min/max variants assert that the operand type matches signedness and then use `AtomicRmwOp::{Min, Max}`.

Private helpers validate argument count, dereference the pointer operand, read scalar or immediate values, call the corresponding atomic interpreter primitive, and write the returned value to `dest` when the intrinsic returns one. `compiler_fence_intrinsic` currently validates its empty argument list but ignores the fence.

## Dependencies

This file depends on `check_intrinsic_arg_count` from `intrinsics/mod.rs`, rustc MIR `BinOp`, rustc atomic ordering values, and Miri's concurrency/data-race atomic order enums. It relies on interpreter APIs such as `deref_pointer`, `read_scalar_atomic`, `write_scalar_atomic`, `atomic_fence`, `atomic_rmw_op_immediate`, `atomic_exchange_scalar`, and `atomic_compare_exchange_scalar`.

## Integration Points

`intrinsics/mod.rs` routes `atomic_*` intrinsics here. The implementation delegates the actual memory-model effects to the concurrency/data-race machinery exported through `crate::*`, so atomic operations participate in Miri's data-race detector, weak-memory mode, and GenMC mode through the lower-level atomic APIs. Pointer-valued atomic arithmetic integrates with `operator.rs` through `atomic_rmw_op_immediate` and Miri's special pointer binary operation handling.

## Risks

Ordering conversion panics on invalid orderings instead of producing user-facing unsupported errors, relying on rustc to supply valid intrinsic generic arguments. Compiler fences are ignored, including in GenMC mode, which is explicitly marked as a FIXME and may miss behaviors in code depending on compiler barriers. RMW type checks use assertions/span bugs for impossible cases, so new intrinsic signatures must keep these invariants aligned. Weak compare-exchange behavior depends on machine configuration and lower layers.

## Test/Build Signals

Build signals are compiler coverage of all atomic intrinsic names and ordering conversions. Behavioral tests should cover each ordering class, invalid failure orderings through rustc-level checks, pointer atomic arithmetic, signed and unsigned min/max, strong and weak compare-exchange, fences, and interaction with data-race/GenMC modes.
