# Research: sources/llvm-project/mlir/lib/Tools/PDLL/AST/NodePrinter.cpp

## Purpose
This file implements debug printing for PDLL AST nodes and PDLL AST types.

## Important APIs/data structures
The private `NodePrinter` class owns a `raw_ostream` and an indentation stack. Public entry points are `Node::print(raw_ostream &)` and `Type::print(raw_ostream &)`. Printing dispatches through `llvm::TypeSwitch` for AST node subclasses and type subclasses.

## Control Flow
Printing begins with `NodePrinter::print` for a type or node. Type printing emits compact names such as `Attr`, `Op<name>`, ranges, tuples, and values. Node printing emits the node kind, pointer, selected metadata, and recursively prints children with tree indentation. Labeled child groups are used for arguments, operands, attributes, result types, inputs, results, replacement values, constraints, and module children.

## Dependencies
The file depends on AST node declarations, LLVM string helpers, `TypeSwitch`, `SaveAndRestore`, and scoped printing utilities.

## Integration Points
This printer supports debugging, tests, and diagnostics that need a textual view of PDLL AST structure. It reflects the node and type variants created in `Nodes.cpp` and `Types.cpp`.

## Risks
The `DefaultUnreachable` cases mean every new AST node or type must be added to the printer. Recursive child printing assumes node ownership/lifetimes are valid and that child ranges are well-formed.

## Test/build signals
Build signal is `MLIRPDLLAST` compilation. Test signals are AST dump checks that verify stable tree shape, type rendering, named tuple elements, callable code blocks, and variable constraints.
