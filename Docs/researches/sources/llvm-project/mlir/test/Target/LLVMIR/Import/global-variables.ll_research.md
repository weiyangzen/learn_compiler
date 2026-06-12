# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/global-variables.ll

## Purpose
This large test validates import of LLVM global variables, initializers, metadata, linkage, visibility, and special runtime globals.

## Important APIs/Data Structures
It covers external and internal globals, struct/vector/string globals, forward and backward address references, GEP constant expressions, recursive pointers, alignment, `dso_local`, thread-local storage, address spaces, many linkage kinds, unnamed-address variants, sections, dense aggregate constants, zero initializers, fp128 vectors, `llvm.global_ctors`, `llvm.global_dtors`, debug metadata on globals, nameless globals, target-specific global attributes, and combined section/alignment attributes.

## Control Flow
The file is primarily declarative, with a few simple functions referenced by constructor/destructor arrays. FileCheck validates generated `llvm.mlir.global` operations and initializer regions.

## Dependencies
It depends on `mlir-translate -import-llvm -split-input-file`, FileCheck, LLVM constant importer support, debug metadata import, and global attribute handling.

## Integration Points
Global import links symbol-table creation, type import, constant-expression lowering, runtime constructor/destructor modeling, and debug metadata.

## Risks
Forward references, recursive initializers, nameless symbol naming, and dense nested constants are high-risk edge cases. Linkage or visibility loss can change object semantics.

## Test/Build Signals
Passing FileCheck output confirms globals are imported with expected attributes, initializer regions, special ctor/dtor operations, and debug metadata.
