# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/IR/Detail/TemplateExtras.h

## Purpose

`TemplateExtras.h` provides small template utilities used by sparse tensor IR detail types. It supplies a generic `raw_ostream` insertion operator for types with a `print(raw_ostream&)` method and a shared predicate for asserting zero-cost wrapper properties.

## Important APIs/data structures

- `has_print_method<T>` is a detection alias for `T::print(llvm::raw_ostream&)`.
- `detect_has_print_method<T>` uses LLVM detection idioms.
- `enable_if_has_print_method<T, R>` gates overloads to printable types.
- `operator<<(llvm::raw_ostream &, T const &)` delegates to `T::print`.
- `IsZeroCostAbstraction<T>` checks trivial copy/destruction, standard layout, and trivial copy/move construction.

## Control Flow

This header does not define runtime control flow beyond the stream operator. At compile time, SFINAE enables the operator only for types that provide the expected print method. The zero-cost predicate is used in `static_assert`s by wrapper types such as `Var`, `DimLvlExpr`, `DimSpec`, and `LvlSpec`.

## Dependencies

The header depends on `<utility>`, LLVM `STLExtras` for detection utilities, and LLVM `raw_ostream`. It is included by `Var.h` and indirectly by dimension/level map detail headers.

## Integration Points

The stream operator lets local IR detail objects integrate with LLVM diagnostic/debug printing without hand-writing overloads for each type. `IsZeroCostAbstraction` codifies the representation expectations of the local wrapper classes used in `SmallVector` and affine parsing helpers.

## Risks

The generic stream operator is broad for any type in the namespace that has a matching `print` method; accidental overload participation could create ambiguity if another operator is added. The zero-cost predicate is stricter than normal correctness requirements, so adding fields or constructors to wrapper classes may require an intentional ABI/performance decision.

## Test/build signals

Build failures in `static_assert(IsZeroCostAbstraction<...>)` are the primary signal. Printing tests that exercise `Var` or mapping diagnostics indirectly validate the insertion operator.
