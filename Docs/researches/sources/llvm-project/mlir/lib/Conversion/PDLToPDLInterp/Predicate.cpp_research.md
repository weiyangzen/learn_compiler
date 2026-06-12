# Research: sources/llvm-project/mlir/lib/Conversion/PDLToPDLInterp/Predicate.cpp

## Purpose
Provides out-of-line behavior for predicate positions used by the PDL-to-PDLInterp matcher construction. The file is intentionally small and completes the parent/depth mechanics declared in `Predicate.h`.

## Important APIs/data structures
Defines `Position::~Position`, `Position::getOperationDepth`, constructors for `AttributePosition`, `OperandPosition`, and `OperandGroupPosition`, and `OperationPosition::isOperandDefiningOp`. These operate on the parent links and predicate kind hierarchy.

## Control Flow
`getOperationDepth` returns the depth directly for an `OperationPosition`; otherwise it climbs parent links until it reaches an operation or the root. Constructors set `parent` to the operation position encoded in their keys. `isOperandDefiningOp` classifies an operation position as the defining operation reached from an operand or operand group parent.

## Dependencies
Includes only local `Predicate.h`. The implementation relies on LLVM/MLIR casting helpers such as `dyn_cast`, `isa_and_nonnull`, and the concrete position classes declared in the header.

## Integration Points
The depth and parent behavior feeds predicate ordering in `PredicateTree.cpp`, root traversal costs, and value materialization in `PDLToPDLInterp.cpp`. Incorrect parent links here would affect nearly every generated matcher position.

## Risks
The file assumes all non-root non-literal positions have valid parent pointers. A missed constructor update in `Predicate.h` could leave `getOperationDepth` returning zero and reorder predicates incorrectly. `isOperandDefiningOp` is also semantic, not just structural: it distinguishes downward defining-op traversal from passthrough operation positions.

## Test/build signals
Compilation validates linkage for the virtual destructor and out-of-line methods. Behavioral tests should indirectly exercise nested operand/result traversal and upward traversal because those depend on correct operation depth and operand-defining classification.
