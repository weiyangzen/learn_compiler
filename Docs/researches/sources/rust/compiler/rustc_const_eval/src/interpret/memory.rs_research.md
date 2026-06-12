# Research: sources/rust/compiler/rustc_const_eval/src/interpret/memory.rs

## Purpose

`memory.rs` implements the MIR interpreter memory subsystem used by CTFE and Miri-like machines. It owns local allocations, adapts global allocations into the active `Machine` provenance model, tracks function pointers and C variadic argument lists, performs pointer dereference checks, runs machine memory hooks, and provides byte/scalar copy/read/write helpers.

The file is the main boundary between typed interpreter values and raw allocation bytes. It enforces allocation kind, mutability, bounds, liveness, alignment, provenance, leak accounting, and special global allocation classes such as functions, vtables, `TypeId`, and statics.

## Important APIs/Data Structures

- `MemoryKind<T>` classifies allocations as stack, caller-location, or machine-specific memory and implements `MayLeak`.
- `AllocKind` and `AllocInfo` summarize allocation size, alignment, kind, and mutability for live, global, function, vtable, type-id, va-list, and dead allocations.
- `FnVal<'tcx, Other>` represents interpreter function pointers as either a resolved `Instance` or machine-specific external function value.
- `Memory<'tcx, M>` stores `alloc_map`, `extra_fn_ptr_map`, `va_list_map`, `dead_alloc_map`, and the `validation_in_progress` hook-suppression flag.
- `AllocRef` and `AllocRefMut` are bounds-checked allocation views used for scalar, byte, uninit, and provenance operations.
- Allocation lifecycle APIs include `allocate_ptr`, `allocate_bytes_ptr`, `insert_allocation`, `reallocate_ptr`, `deallocate_ptr`, `make_const_heap_ptr_global`, `alloc_mark_immutable`, and `take_leaked_allocations`.
- Access APIs include `get_ptr_alloc`, `get_ptr_alloc_mut`, `get_alloc_raw`, `get_alloc_raw_mut`, `read_bytes_ptr_strip_provenance`, `write_bytes_ptr`, `mem_copy`, and `mem_copy_repeatedly`.
- Pointer introspection APIs include `global_root_pointer`, `ptr_try_get_alloc_id`, `ptr_get_alloc_id`, `get_ptr_fn`, `get_ptr_va_list`, `get_ptr_vtable_ty`, `get_ptr_type_id`, and `scalar_may_be_null`.

## Control Flow

Allocation begins with `allocate_ptr` or `allocate_bytes_ptr`, which builds an `Allocation`, reserves an `AllocId`, asks `Machine::init_local_allocation` for allocation extra state, stores the allocation in `alloc_map`, and returns a machine-adjusted root pointer through `Machine::adjust_alloc_root_pointer`.

Global accesses enter through `global_root_pointer`, `get_global_alloc`, or `get_alloc_raw`. A global allocation may be borrowed directly from `tcx` if the machine can use it as-is, or copied into `alloc_map` under `M::GLOBAL_KIND` when the machine needs owned, adjusted storage. Static lookup may force `eval_static_initializer`; function, vtable, and type-id allocations are rejected for normal memory dereference.

Memory access is checked in layers. `ptr_try_get_alloc_id` asks the machine to recover an allocation and offset from a maybe-pointer. `check_and_deref_ptr` validates non-zero accesses against live allocation size and signed in-bounds ranges. `get_ptr_alloc` and `get_ptr_alloc_mut` then run `before_alloc_access`, read/write hooks, mutability checks, and return `AllocRef` views. Alignment is checked separately via `is_ptr_misaligned`, `check_misalign`, and `check_ptr_align` so out-of-bounds diagnostics can take precedence.

Deallocation removes local allocation state from `alloc_map`, rejects globals, immutable allocations, wrong allocation kinds, non-zero offsets, and layout mismatches, invokes `Machine::before_memory_deallocation`, and records the allocation size/alignment in `dead_alloc_map` for later dangling-pointer diagnostics.

`mem_copy_repeatedly` performs explicit source and destination access checks, triggers read hooks before write hooks, copies bytes, initialization masks, and provenance, rejects overlapping `copy_nonoverlapping`, and optimizes repeated one-byte copies. Validation mode temporarily suppresses machine read/write hooks via `run_for_validation_mut` and `run_for_validation_ref`.

## Dependencies

- Uses `rustc_middle::mir::interpret` allocation, scalar, pointer, provenance, and global allocation types re-exported by `interpret/mod.rs`.
- Depends on `Machine` hooks for allocation initialization, global adjustment, provenance lookup, alignment policy, memory access tracking, allocation salts, and extern/static behavior.
- Uses `rustc_abi` for `Size` and `Align`, `rustc_ast::Mutability`, and `TyCtxt` global allocation queries.
- Cooperates directly with `place.rs` through `MPlaceTy` and with `stack.rs` through stack allocation kinds and vararg cleanup.
- Diagnostic paths use interpreter UB/unsupported macros and `ConstEvalErrKind` for const-heap globalization errors.

## Integration Points

- `place.rs` calls `get_place_alloc`, `get_place_alloc_mut`, allocation constructors, byte copies, and pointer-to-place helpers when places must live in memory.
- `operand.rs` reads `AllocRef` scalar data when an operand with scalar or scalar-pair ABI can be loaded as an immediate.
- `stack.rs` allocates stack locals and varargs with `MemoryKind::Stack` and deallocates their backing allocations on storage death or frame pop.
- `step.rs` relies on memory routines indirectly through assignment, aggregate construction, call argument handling, pointer/ref rvalues, and repeat copies.
- Machine implementations integrate via hooks such as `before_alloc_access`, `before_memory_read`, `before_memory_write`, `before_access_global`, `adjust_global_allocation`, and `ptr_get_alloc`.

## Risks

- Zero-sized accesses are subtle: many helpers intentionally return `None` for size zero, but alignment checks may still need to run before short-circuiting.
- Hook ordering matters, especially in `mem_copy_repeatedly`, where the read hook must precede the write hook for aliasing models.
- Global allocation adaptation can either borrow or copy data; callers using raw allocation access must understand whether hooks and mutation are still required.
- `dead_alloc_map` is diagnostic and provenance-sensitive state; forgetting to record deallocations or garbage-collect unreachable dead IDs can skew dangling-pointer behavior.
- `validation_in_progress` suppresses hooks and is non-nestable; misuse can hide real reads/writes from machine analyses.
- Allocation kind mismatches and mutability checks are part of UB enforcement, so changing allocation classification can affect CTFE/Miri observable behavior.

## Test/Build Signals

- Compile-time type checking covers the generic `Machine` hooks and provenance adaptation constraints.
- Debug assertions check allocation size bounds, local/global allocation kind assumptions, and non-overlapping copy invariants.
- Runtime interpreter tests should cover allocation/deallocation, use-after-free, immutable writes/deallocations, wrong deallocation layout/kind, global static/function/vtable/type-id dereferences, pointer arithmetic bounds, alignment errors, zero-sized access behavior, and leak detection.
- Miri-style tests are important for hook ordering, provenance-preserving copies, validation-mode hook suppression, vararg pointers, and machine-specific global allocation adjustment.
- `DumpAllocs`, `print_alloc_bytes_for_diagnostics`, and allocation tracing provide diagnostic signals when tests fail.
