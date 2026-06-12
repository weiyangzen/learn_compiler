# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Transforms/ACCImplicitDeclare.cpp

## Purpose
Marks global variables with `acc.declare copyin` when they must be visible from OpenACC device code, while hoisting non-constant direct global address uses out of compute regions when normal data mapping is preferable.

## Important APIs/data structures
The file defines `ACCImplicitDeclare`, `GlobalOpSetT`, `isGlobalUseCandidateForHoisting`, `isValidForAccDeclare`, `hasRelevantRecipeUse`, `hoistNonConstantDirectUses`, `collectGlobalsFromDeviceRegion`, and `addDeclareAttr`. It relies on `AddressOfGlobalOpInterface`, `GlobalVariableOpInterface`, `IndirectGlobalAccessOpInterface`, recipes, routines, `SymbolTable`, and `OpenACCSupport`.

## Control Flow
The pass first walks compute constructs and `acc.compute_region` ops, moving non-constant address-of globals before the ACC op and wiring hoisted values through compute-region inputs. It then collects globals referenced from compute regions, ACC routines, declared global initializer regions, and only-used recipe regions. Finally it annotates collected non-function globals with `acc.declare` using the copyin data clause.

## Dependencies
Depends on OpenACC dialect interfaces, OpenACC support analysis, function interfaces, symbol lookup, and type switching.

## Integration Points
Runs before GPU module insertion so declared globals can be copied to the GPU module. It also complements `ACCImplicitData`: hoisted globals can be implicitly mapped, while constants/routine globals become declared device globals.

## Risks
Hoisting changes where address computations occur, so `wireHoistedValueThroughIns` must preserve semantics for compute-region operands. Recipe processing is gated by symbol-use heuristics and may miss indirect or nonstandard recipe references. The pass currently only annotates globals and has a TODO about constructor/runtime mapping actions.

## Test/build signals
Tests should include constant versus non-constant globals in compute regions, function symbols, routines, indirect global access, recipe init/destroy/copy/combiner regions, already-declared globals, and hoisted values wired through compute-region inputs.
