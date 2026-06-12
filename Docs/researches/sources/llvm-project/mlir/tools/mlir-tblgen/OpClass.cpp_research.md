# Research: sources/llvm-project/mlir/tools/mlir-tblgen/OpClass.cpp

## Purpose
`OpClass.cpp` implements the small `OpClass` wrapper used by op generation to create C++ operation classes with standard MLIR `Op` inheritance boilerplate and user-provided extra declarations.

## Important APIs/Data Structures
The implemented methods are `OpClass::OpClass` and `OpClass::finalize`. `OpClass` derives from `mlir::tblgen::Class`, stores extra declaration/definition strings, and owns a reference to the `ParentClass` representing `::mlir::Op`.

## Control Flow
The constructor initializes the base `Class`, records extra declaration strings, adds `::mlir::Op` as the parent, inserts the concrete op class name as the first template parameter, and declares public `using` declarations for `Op::Op`, `Op::print`, `Adaptor`, `GenericAdaptor<RangeT>`, and `FoldAdaptor`. `finalize` first delegates to `Class::finalize`, restores public visibility, and appends `ExtraClassDeclaration`.

## Dependencies
The file includes `OpClass.h`, which in turn depends on `mlir/TableGen/Class.h`.

## Integration Points
Operation definition generation uses `OpClass` to build emitted C++ op classes. Traits are added through the parent class template parameter list, and generated or handwritten extra declarations are appended at finalization.

## Risks
The generated aliases must stay aligned with adaptor naming conventions from op generation. Appending extra declarations after `Class::finalize` means visibility and ordering are intentional; changing it can alter public API layout. The constructor assumes all op classes inherit from `::mlir::Op`.

## Test/Build Signals
Build coverage comes from `mlir-tblgen`. Functional signals are op definition generator tests that check emitted op class inheritance, trait template parameters, adaptor aliases, fold adaptor aliases, and placement of extra class declarations.
