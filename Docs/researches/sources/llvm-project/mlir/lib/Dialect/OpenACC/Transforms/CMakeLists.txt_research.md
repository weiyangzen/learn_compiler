# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Transforms/CMakeLists.txt

## Purpose
Defines the `MLIROpenACCTransforms` dialect library and enumerates the OpenACC transform implementation files built into it.

## Important APIs/data structures
Uses `add_mlir_dialect_library` with transform sources, generated-table dependencies, and public link libraries. The listed sources include routine lowering, compute lowering, implicit data/declare/routine passes, specialization passes, legalization passes, and verifier passes.

## Control Flow
CMake configures one library target. It declares additional OpenACC include roots, generated dependencies for passes/ops/enums/attributes/interfaces, and public link dependencies on MLIR analysis, dialect, pass, SCF, transform, support, and OpenACC utility libraries.

## Dependencies
Depends on generated OpenACC pass/op/interface/type/attribute headers and links `MLIROpenACCAnalysis`, `MLIROpenACCDialect`, `MLIROpenACCUtils`, Func, Arith, SCF, IR, Pass, Support, Analysis, and Transforms.

## Integration Points
This target is the build aggregation point for all OpenACC transform passes in this subset. Downstream tools or libraries link this target to register and run the passes.

## Risks
Missing a source file here prevents a pass from being built even if headers declare it. Missing generated dependencies can cause parallel build races. Link dependency omissions surface as unresolved symbols from shared utilities or dialects.

## Test/build signals
Primary signal is successful CMake/Ninja build of `MLIROpenACCTransforms`. Changes to pass source lists should be validated by building MLIR OpenACC tools and any pass registration tests.
