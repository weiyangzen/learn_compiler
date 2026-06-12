# Research: sources/llvm-project/mlir/include/mlir/Dialect/Index/IR/IndexEnums.td

## Purpose

`IndexEnums.td` defines enum-backed attributes for the Index dialect. Its primary content is the comparison predicate enum used by `index.cmp`.

## Important APIs and Data Structures

- `IndexCmpPredicate` is an `I32EnumAttr` with cases `eq`, `ne`, signed comparisons `slt/sle/sgt/sge`, and unsigned comparisons `ult/ule/ugt/uge`.
- `IndexCmpPredicateAttr` wraps the enum as an Index dialect enum attribute with mnemonic `cmp_predicate`.
- The enum's C++ namespace is `::mlir::index`.

## Control Flow

TableGen consumes this file to generate enum declarations, definitions, and attribute classes. `IndexOps.td` references `IndexCmpPredicateAttr` in the `index.cmp` operation, so parsing a compare operation parses a predicate attribute and folding/canonicalization can switch on the generated enum.

## Dependencies

The file includes `IndexDialect.td` and `mlir/IR/EnumAttr.td`. It depends on the Index dialect record being available before defining dialect attributes.

## Integration Points

Generated declarations are included by `IndexAttrs.h`. The compare op in `IndexOps.td` depends on this attribute for its `pred` argument. Any conversion or canonicalization of `index.cmp` should use the generated enum values instead of string comparisons.

## Risks

Predicate numeric values and spellings are part of textual IR and generated C++ APIs. Changing them can break IR compatibility or conversion logic. Signed and unsigned predicates must remain distinct because the Index dialect treats `index` as signless except where operations explicitly choose signedness.

## Test and Build Signals

Build signals include generated `IndexEnums.h.inc` and `IndexEnums.cpp.inc`. Test signals include parser/printer round trips for every predicate and fold/canonicalization tests for `index.cmp` using signed and unsigned comparisons.
