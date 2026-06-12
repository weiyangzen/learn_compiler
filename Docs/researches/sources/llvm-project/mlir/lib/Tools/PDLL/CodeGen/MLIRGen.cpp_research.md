# Research: sources/llvm-project/mlir/lib/Tools/PDLL/CodeGen/MLIRGen.cpp

## Purpose
This file lowers PDLL AST modules to MLIR modules containing PDL dialect operations.

## Important APIs/data structures
The public entry point is `mlir::pdll::codegenPDLLToMLIR`. The private `CodeGen` owns an `OpBuilder`, an ODS context reference, a source manager, and a scoped hash table mapping AST variable declarations to generated MLIR values.

## Control Flow
Generation creates a `ModuleOp`, walks top-level declarations, and emits `pdl::PatternOp` bodies for pattern declarations. Statements generate PDL erase, replace, rewrite nesting, variable declarations, or callable bodies. Expressions generate PDL attributes, types, operations, ranges, member accesses, and native callable applications. Variables without initializers are synthesized from type and constraints. Native callables become `pdl::ApplyNativeConstraintOp` or `pdl::ApplyNativeRewriteOp`; PDLL-bodied callables are inlined with scoped variable bindings. The final module is verified before being returned.

## Dependencies
The file depends on MLIR asm parsing, PDL dialect ops/types, MLIR builders/verifier, PDLL AST/context/types, ODS context and operation metadata, scoped hash tables, and `TypeSwitch`.

## Integration Points
This is the primary compiler bridge from PDLL source AST to PDL IR. It feeds `CPPGen.cpp` and any tool that wants PDL MLIR output from PDLL.

## Risks
Several unsupported or invalid cases are guarded by asserts or `llvm_unreachable`, assuming parser/semantic validation happened earlier. Has-bounded-recursion is explicitly dropped because PDL lacks modeling here. Attribute/type literals are parsed and asserted valid.

## Test/build signals
Build signal is `MLIRPDLLCodeGen` compilation. Behavioral signals include generated PDL verification, tests for constraints, rewrites, member access, operation construction, tuple/range lowering, and invalid AST rejection before codegen.
