# Research: sources/rust/compiler/rustc_middle/src/ty/layout.rs

## Purpose

`layout.rs` adapts rustc type information to target ABI layout and function ABI queries. It defines layout error reporting, size skeletons for conservative type-size comparisons, helper context traits, type-to-ABI field projection, pointer metadata discovery, unwind classification, and `FnAbi` query wrappers.

## Important APIs and Data Structures

- Extension traits `IntegerExt`, `FloatExt`, and `PrimitiveExt` convert ABI primitives to and from Rust types.
- Constants `WIDE_PTR_ADDR`, `WIDE_PTR_EXTRA`, and `MAX_SIMD_LANES` describe wide pointer fields and SIMD limits.
- `ValidityRequirement`, `SimdLayoutError`, `LayoutError`, and `FnAbiError` model layout and ABI diagnostics.
- `LayoutCx` carries a `LayoutCalculator` plus `TypingEnv`.
- `SizeSkeleton` conservatively represents known sizes or potentially wide pointers for transmute-like checks.
- `HasTyCtxt`, `HasTypingEnv`, `MaybeResult`, `LayoutOfHelpers`, `LayoutOf`, `FnAbiOfHelpers`, and `FnAbiOf` provide context-polymorphic query adapters.
- The `TyAbiInterface` impl for `Ty` supplies variant layout, field layout, pointee information, and type-category predicates.
- `fn_can_unwind` classifies functions and ABIs for unwind behavior.

## Control Flow

Layout helpers generally flow through a context's `typing_env` and `tcx`. `LayoutOf::spanned_layout_of` calls `tcx.layout_of`, maps `LayoutError` through the context hook, and returns either a raw layout or a `Result` depending on `MaybeResult`. `SizeSkeleton::compute` first tries full `layout_of`; if the type is too generic, it recursively recognizes references, raw pointers, arrays with generic consts, newtype-like ADTs, nullable pointer optimized enums, aliases, and pattern types.

The `TyAbiInterface` implementation projects fields by matching `TyKind`: wide pointers expose address and metadata fields, closures and coroutine closures forward to tupled upvars, coroutines use state or prefix fields, ADTs use variant field definitions or discriminant tag layouts, and pattern types forward to their base. Pointee discovery recurses through references, boxes, `MaybeDangling`, fields, and niche-optimized enums to compute dereferenceability and alignment metadata. `FnAbiOf` wrappers call function ABI queries and attach spans or request details to errors.

## Dependencies

The file depends on `rustc_abi` layout primitives, target specs and x86 ABI options, `TyCtxt`, `TyCtxtAt`, `TypingEnv`, `TyKind`, normalization with `Unnormalized`, coroutine args, codegen attributes, HIR mutability and lang items, `FnAbi`, diagnostics, and target data layout.

## Integration Points

This is a central integration layer for codegen, const evaluation, MIR validation, transmute checks, ABI lowering, and diagnostics. `LayoutCx` and the extension traits let consumers compute layouts without manually forming query inputs. `fn_can_unwind` feeds MIR cleanup decisions and backend `nounwind` attributes. `OffloadMetadata::handle_abi` uses `TyAbiInterface::field` for scalar-pair arguments in another listed file.

## Risks

Layout behavior is target- and typing-environment-sensitive. Incorrect normalization or error conversion can hide real layout failures or ICE on generic code. `SizeSkeleton` must stay conservative, especially around generic const arrays, pointer metadata, nullable pointer optimizations, pattern `!null`, and recursion limits. Field projection must match `rustc_abi` layout shapes exactly; a mismatch can corrupt codegen. Unwind classification affects both correctness and optimization.

## Test and Build Signals

Signals include layout tests for DSTs, wide pointers, enum niche optimizations, transparent/newtype wrappers, SIMD lane limits, generic const arrays, pattern types, coroutines, and normalization failures. ABI tests should cover `extern "*-unwind"` variants, panic strategies, `#[rustc_nounwind]`, `panic_in_drop`, function pointer ABI, instance ABI, and optimized versus non-optimized ABI attribute deduction.
