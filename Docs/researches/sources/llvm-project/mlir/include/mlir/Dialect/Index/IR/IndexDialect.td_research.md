# Research: sources/llvm-project/mlir/include/mlir/Dialect/Index/IR/IndexDialect.td

## Purpose

`IndexDialect.td` defines the Index dialect record for MLIR ODS. It documents the semantics of scalar `index` operations, especially target-independent folding under 32-bit and 64-bit index widths.

## Important APIs and Data Structures

- `IndexDialect` has dialect name `index` and C++ namespace `::mlir::index`.
- `hasConstantMaterializer = 1` enables materializing Index constants.
- `useDefaultAttributePrinterParser = 1` enables default attribute parsing/printing.
- Extra class declarations add `registerAttributes()` and `registerOperations()`.

## Control Flow

The dialect definition is consumed by TableGen to generate dialect declarations. At runtime, the dialect class registers generated operations and attributes and provides constant materialization. Folding semantics described here guide operation folders so 64-bit APInt folding remains valid for unknown eventual pointer width.

## Dependencies

The file includes `mlir/IR/DialectBase.td`. It depends on operation and attribute definitions in sibling files that include this dialect record.

## Integration Points

`IndexOps.td` derives all Index operations from this dialect. `IndexEnums.td` attaches enum attributes to this dialect. The generated dialect class is exposed through `IndexDialect.h` and built by `add_mlir_dialect(IndexOps index)`.

## Risks

The dialect's target-independent folding contract is subtle: operations whose upper 32 bits can affect lower 32 bits must not be folded unless truncation-equivalence holds. Violating that rule can produce wrong code when lowering to 32-bit targets.

## Test and Build Signals

Build signals include generated dialect declarations and successful registration hooks. Test signals include constant materialization, parser/printer behavior for Index attributes, and folding tests that compare 32-bit and 64-bit target semantics for division, remainder, and shifts.
