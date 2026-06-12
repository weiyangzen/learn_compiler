# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/OpenACCUtilsLoop.h

## Purpose
`OpenACCUtilsLoop.h` declares utilities for cloning OpenACC regions and converting `acc.loop` operations into SCF constructs. It is the main header-level API for loop lowering outside the operation definitions themselves.

## Important APIs/Data Structures
- `cloneACCRegionInto` clones a single-block OpenACC region into a destination block, maps arguments, replaces requested results with `acc.yield` operands, erases terminators, and returns replacement values plus the insertion point.
- `wrapMultiBlockRegionWithSCFExecuteRegion` clones a multi-block region into `scf.execute_region`, replacing exit terminators with `scf.yield`.
- `convertACCLoopToSCFFor` converts structured `acc.loop` to `scf.for`, optionally applying collapse.
- `convertACCLoopToSCFParallel` converts `acc.loop` to `scf.parallel`.
- `convertUnstructuredACCLoopToSCFExecuteRegion` handles unstructured loops via `scf.execute_region`.

## Control Flow
The utilities clone or lower OpenACC loop regions while preserving SSA mappings through `IRMapping`. Structured loops become SCF loops with index-typed induction variables; unstructured regions are wrapped so control flow remains representable in SCF.

## Dependencies
The header includes generated `OpenACC.h`, SCF dialect declarations, and `IRMapping`. It depends on `LoopOp`, `RewriterBase`, `Block::iterator`, and SCF operation classes.

## Integration Points
Host fallback, orphan loop conversion, and device-lowering passes can call these utilities rather than duplicating loop conversion mechanics. They connect `acc.loop` semantics from `OpenACCOps.td` to SCF passes and canonicalizations.

## Risks
`cloneACCRegionInto` requires a single-block source; using it on unstructured regions would lose control-flow information. Collapsed loop conversion must preserve bounds, steps, yielded values, and induction-variable type conversions. Replacing terminators in multi-block regions must distinguish real exits from internal branches.

## Test/Build Signals
Tests should convert representative `acc.loop` forms to `scf.for`, `scf.parallel`, and `scf.execute_region`, including collapsed loops, yielded results, non-index bounds, and multi-block control flow. Build success validates declarations against loop utility implementations.
