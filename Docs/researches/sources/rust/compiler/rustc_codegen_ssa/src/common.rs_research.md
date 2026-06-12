# Research: sources/rust/compiler/rustc_codegen_ssa/src/common.rs

## Purpose

`common.rs` defines backend-neutral primitive enums and helpers shared by codegen lowering. It bridges MIR/type-level concepts to backend operations without committing to LLVM-specific types, and contains small target-specific utilities for inline assembly constants and Windows import name decoration.

## Important APIs and Data Structures

- `IntPredicate` and `RealPredicate` enumerate integer and floating comparison predicates used by builder traits.
- `AtomicRmwBinOp` lists atomic read-modify-write operations in backend-neutral form.
- `SynchronizationScope` distinguishes single-thread and cross-thread atomic synchronization scopes.
- `TypeKind` abstracts backend type categories such as integer, vector, pointer, metadata, scalable vector, bfloat, and target extension kinds.
- `build_langcall` resolves a lang item into a monomorphic `Instance`, its ABI, and its function address.
- `shift_mask_val` builds an integer or vector mask for valid shift amounts.
- `asm_const_to_str` converts a scalar MIR const into the textual form needed by inline/global assembly.
- `is_mingw_gnu_toolchain` identifies the MinGW GNU target flavor.
- `i686_decorated_name` implements 32-bit Windows symbol decoration for imported DLL symbols.

## Control Flow

`shift_mask_val` dispatches on backend `TypeKind`; integer masks are width minus one, and vector masks recursively compute an element mask then splat it. `asm_const_to_str` asserts the const is scalar, extracts bits with the layout size, and formats signed or unsigned integer values based on the Rust type. `i686_decorated_name` decides whether to add LLVM's no-mangle marker, a calling-convention prefix, and a byte-count suffix depending on import name type, symbol kind, MinGW/MSVC behavior, and calling convention.

## Dependencies

The helpers depend on the backend `BuilderMethods` trait for constructing constants and querying type shape. They also use `rustc_middle` MIR constants and type layouts, `rustc_hir::LangItem`, `rustc_session::cstore` DLL import metadata, and `rustc_target::spec` target descriptors.

## Integration Points

Comparison predicates are consumed by arithmetic and comparison lowering in `base.rs` and MIR codegen. `shift_mask_val` is used by `base::build_shift_expr_rhs`. `asm_const_to_str` is used while lowering `global_asm!`. Windows decoration feeds linker/import-library behavior in backend and link stages. The `StableHash` no-op implementation for `ModuleCodegen` exists because CGU creation has special dep-graph behavior.

## Risks

These utilities encode target ABI details. Incorrect i686 decoration can produce missing imports or duplicated symbol names. `asm_const_to_str` assumes promoted asm constants are scalar integer values and will `span_bug!` otherwise. `shift_mask_val` depends on backend type classification being accurate, especially for vector element types.

## Test and Build Signals

Good coverage comes from codegen tests for shifts, vector shifts, inline/global asm constants, Windows GNU/MSVC import naming, and atomic lowering. Cross-target builds for i686 Windows are especially useful for detecting name decoration regressions.
