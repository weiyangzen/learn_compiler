# Research: sources/llvm-project/polly/include/polly/CodeGen/IRBuilder.h

## Purpose
Declares Polly's IR builder extensions for annotating generated SCoP code with loop-parallel and alias-scope metadata.

## Important APIs/data structures
Defines `ScopAnnotator`, `IRInserter`, and `PollyIRBuilder` as `llvm::IRBuilder<llvm::ConstantFolder, IRInserter>`. `ScopAnnotator` manages active loops, parallel-loop access groups, alias-scope domains/maps, alternative alias bases, and a `BandAttr` environment stack.

## Control flow
`IRInserter::InsertHelper` delegates instruction insertion to LLVM, then asks the annotator to annotate new instructions. The annotator builds alias scopes from a `Scop`, pushes/pops loops, annotates instructions and loop latches, and supports alternative base-pointer mappings.

## Dependencies
Depends on LLVM `IRBuilder`, `MapVector`, metadata nodes, loops, ScalarEvolution, instructions, and Polly `Scop`/`BandAttr`.

## Integration points
Used by nearly all Polly codegen helpers to ensure generated IR carries metadata needed by later LLVM optimizations.

## Risks
Metadata mistakes can cause missed optimizations or incorrect alias/parallel assumptions. The loop attribute stack assumes disciplined push/pop nesting.

## Test/build signals
Compilation validates type integration; LLVM IR checks in Polly tests validate expected loop metadata and alias scopes.
