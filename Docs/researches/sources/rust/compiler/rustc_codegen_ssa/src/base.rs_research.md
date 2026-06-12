# Research: sources/rust/compiler/rustc_codegen_ssa/src/base.rs

## Purpose

`base.rs` is the central backend-neutral codegen driver for `rustc_codegen_ssa`. It contains low-level helpers used while translating MIR to backend IR, entry-wrapper construction, global assembly lowering, allocator-shim decisions, incremental CGU reuse decisions, and the top-level `codegen_crate` orchestration that feeds modules to the backend write pipeline.

## Important APIs and Data Structures

- `bin_op_to_icmp_predicate` and `bin_op_to_fcmp_predicate` map MIR comparison `BinOp`s to backend-neutral integer and floating predicates from `common.rs`.
- `compare_simd_types` emits vector comparisons and sign-extends LLVM-style boolean vector results to the requested SIMD return type.
- `validate_trivial_unsize`, `unsize_ptr`, and `coerce_unsized_into` implement pointer and ADT unsizing, including slice metadata, trait-object vtables, and trait upcasting.
- `build_shift_expr_rhs` adapts MIR shift RHS values to homogeneous backend shift operations and masks checked shifts.
- `wants_wasm_eh`, `wants_msvc_seh`, and `wants_new_eh_instructions` centralize target exception-handling mode decisions.
- `codegen_instance` delegates an `Instance` to MIR codegen.
- `codegen_global_asm` resolves `global_asm!` operands into backend `GlobalAsmOperandRef`s.
- `maybe_create_entry_wrapper` generates the C/UEFI entry function that calls Rust's `start` lang item and user `main`.
- `allocator_kind_for_codegen`, `needs_allocator_shim_for_linking`, and `allocator_shim_contents` decide allocator shim emission and contents.
- `codegen_crate` is the top-level codegen scheduler for CGUs.
- `CrateInfo::new` snapshots crate/link/debugger/LTO metadata for later backend and linker stages.
- `determine_cgu_reuse` classifies a CGU as no reuse, pre-LTO reuse, or post-LTO reuse.

## Control Flow

`codegen_crate` validates target CPU options, collects and partitions mono items, optionally pre-forces CGU queries for incremental mode, emits an allocator module if needed, starts asynchronous backend codegen, orders CGUs by alternating large and small units, computes reuse, then submits either freshly compiled modules or cached pre/post-LTO modules to the coordinator. It tracks manual `-Ztime-passes` accounting because the main thread can block while the backend runs.

The unsizing path starts from `coerce_unsized_into`, which distinguishes pointer-like and ADT coercions. Pointer coercions call `unsize_ptr`, which delegates metadata construction to `unsized_info`. Trait-object cases either reuse the existing vtable for no-op upcasts, load a supertrait vtable entry, or request a new vtable from `meth::get_vtable`.

Entry wrapper generation checks whether the wrapper belongs in the current CGU, declares the platform entry symbol, constructs `argc` and `argv` with `get_argc_argv`, calls the `start` lang item, and returns the converted result.

## Dependencies

The file depends heavily on `rustc_middle` for MIR, type layout, instances, mono items, dependency formats, and queries. It uses `rustc_session` target/session configuration, `rustc_ast::expand::allocator` for allocator shim method descriptions, `rustc_trait_selection` for validating trait-object upcasts, and crate-local modules including `back::write`, `back::link`, `common`, `meth`, `mir`, `traits`, and `assert_module_sources`.

## Integration Points

`base.rs` integrates with backend implementations through `BuilderMethods`, `CodegenMethods`, `AsmCodegenMethods`, and `ExtraBackendMethods`. The top-level provider installed by `provide` sets `backend_optimization_level`, using codegen attributes gathered by `codegen_attrs.rs`. `CrateInfo::new` feeds linker and LTO code in `back`, while `codegen_crate` hands `ModuleCodegen` and `CachedModuleCodegen` values to `back::write`.

## Risks

Trait-object unsizing relies on invariants about unchanged principal trait refs and associated bounds; relaxing type-system `Unsize` rules without updating these checks could make vtable reuse unsound. `build_shift_expr_rhs` assumes integer widths up to 256 in one extension path. `codegen_crate` coordinates parallel precompilation and backend submission, so missed error checks can hang compilation. `determine_cgu_reuse` must match LTO mode precisely or stale cached artifacts could be reused at the wrong compilation stage.

## Test and Build Signals

Useful signals include incremental compilation tests that assert CGU reuse, codegen tests for unsizing and trait upcasting, target-specific entry point tests for `main_needs_argc_argv` and UEFI, global assembly tests for const and symbol operands, allocator shim tests, and LTO builds that exercise pre/post-LTO reuse. Runtime regressions are likely to surface as linker failures, invalid vtable calls, wrong shift semantics, or missed entry symbols.
