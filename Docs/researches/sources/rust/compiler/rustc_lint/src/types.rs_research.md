# Research: sources/rust/compiler/rustc_lint/src/types.rs

## Purpose

This file is the top-level implementation for several type-related lints in `rustc_lint`: useless comparisons, overflowing literals, enum variant size differences, invalid NaN comparisons, wide pointer comparisons, function pointer comparisons, invalid atomic orderings, and nullable-pointer layout helpers used by FFI checks.

## Important APIs and Data Structures

- `TypeLimits`: late lint pass for `UNUSED_COMPARISONS`, `OVERFLOWING_LITERALS`, `INVALID_NAN_COMPARISONS`, `AMBIGUOUS_WIDE_POINTER_COMPARISONS`, and `UNPREDICTABLE_FUNCTION_POINTER_COMPARISONS`.
- `VariantSizeDifferences`: late pass for enum layout imbalance.
- `InvalidAtomicOrdering`: late pass for unsupported `Ordering` arguments.
- `ComparisonOp`: normalizes binary operators and comparison method/trait calls for pointer comparison checks.
- `repr_nullable_ptr`, `ty_is_known_nonnull`, `get_nullable_type`, `transparent_newtype_field`: layout/niche helpers used by `types/improper_ctypes.rs`.
- Submodules: `literal` implements literal overflow checking; `improper_ctypes` implements FFI-safety lints and is re-exported as `ImproperCTypesLint`.

## Control Flow

`TypeLimits::check_lit` tracks negated literals and delegates to `literal::lint_literal`. `TypeLimits::check_expr` handles unary negation bookkeeping, binary comparisons, comparison trait functions, and comparison method calls. For binary comparisons it first checks integer range usefulness with local `check_limits`; useful comparisons then flow through NaN, wide-pointer, and function-pointer lints.

`lint_nan` detects diagnostic items for floating-point `NAN` constants and emits equality/ordering diagnostics with suggestions where spans are available. `lint_wide_pointer` peels borrows, recognizes raw pointers and `NonNull` to unsized pointees, then suggests address-only or address-plus-metadata comparison. `lint_fn_pointer` recognizes direct function pointers and `Option<fn>` comparisons, emitting warnings or `ptr::fn_addr_eq` suggestions for equality/inequality.

`repr_nullable_ptr` analyzes Option-like two-variant enums and pattern types. It checks for a single non-null field, verifies same-size layout via `SizeSkeleton`, inspects scalar valid ranges, and returns the nullable representation type accepted by FFI logic.

`VariantSizeDifferences::check_item` handles enums with direct tag encoding, subtracts tag size from variant layouts, and warns when the largest data payload is more than three times the second largest.

`InvalidAtomicOrdering::check_expr` runs three targeted checks: load/store method calls, `fence`/`compiler_fence`, and compare-exchange/update/fetch-update failure orderings.

## Dependencies

The file depends on HIR, AST literal kinds, type layout (`LayoutOf`, `SizeSkeleton`, `BackendRepr`), diagnostic item lookup, lang item lookup for `Option`, atomic diagnostic names, and lint diagnostic structs from `crate::lints`. It also depends on `types/literal.rs` for range helpers and literal linting, and on `types/improper_ctypes.rs` for the exported FFI lint pass.

## Integration Points

The nullable pointer helpers are consumed by `improper_ctypes` to permit FFI-safe Option-like pointer enums. `OVERFLOWING_LITERALS` is declared here but implemented mostly in `literal.rs`. The comparison linting path must coordinate with operator overloading and diagnostic names for `PartialEq`, `PartialOrd`, `Ord`, and comparison free functions. Atomic ordering linting is tied to standard-library diagnostic items for atomic types and `Ordering`.

## Risks

Many checks rely on layout queries and diagnostic item names; target-specific layout changes or renamed diagnostic items can affect behavior. `TypeLimits` negation bookkeeping is stateful and can produce wrong spans if traversal ordering changes. Pointer/function pointer suggestions are heavily span-composed and may fail in macro or desugared contexts. Nullable-pointer logic contains `bug!`/`unreachable!` assumptions if layout invariants fail. Atomic checks intentionally skip extension traits by requiring inherent impls on diagnostic `Atomic`.

## Test/Build Signals

Relevant tests include overflowing literal UI cases, useless signed/unsigned comparisons, `NAN` equality and ordering comparisons, pointer metadata comparisons for slices and trait objects, function pointer and `Option<fn>` equality, enum variant size warnings, nullable pointer FFI cases, and invalid atomic ordering calls. Build signals include breakage from changes to `rustc_middle::ty`, layout APIs, diagnostic item symbols, or diagnostic payload shapes.
