# Research: sources/llvm-project/polly/test/CodeGen/exprModDiv.ll

## Purpose
Tests modulo/division expression codegen using a reduced Polly CodeGen LLVM IR fixture.

## Important APIs/Data Structures
The fixture defines defined function(s): `exprModDiv`; IR constructs: phi nodes; GEP address arithmetic; loads; stores; branches; integer comparisons; signed division; unsigned division; unsigned remainder. The test data structures are LLVM IR basic blocks, SSA values, Polly SCoP statements, and any metadata or check directives embedded in this file.

## Control Flow
The test enters through `exprModDiv` then executes loop-shaped basic blocks that Polly recognizes as candidate SCoP regions and imported JScop scheduling/access information drives the transformed memory references. Branches, PHIs, and memory operations in the fixture form the reduced control-flow shape that Polly must analyze and regenerate.

## Dependencies
lit RUN tooling: `opt`, `FileCheck` Polly pass coverage: JScop import; Polly code generation; AST generation. FileCheck prefixes: `CHECK`, `POW2`, `RUN`. The file relies on lit substitutions such as `%s` and `%loadNPMPolly` supplied by the Polly test configuration.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` command(s) and with LLVM `opt` by loading `%loadNPMPolly`. The `FileCheck` assertions document the expected transformed IR, metadata, AST, diagnostics, or statistics.

## Risks
division and remainder expressions can be misexpanded when signs, floors, or parameter ranges are mishandled; PHI nodes and scalar escapes can lose dominance or value mapping during outlining; imported access relations must match LLVM pointer types, alignments, and dimensions.

## Test/Build Signals
The direct test signal comes from `opt %loadNPMPolly '-passes=polly-custom<import-jscop;codegen>' -S < %s | FileCheck %s`; `opt %loadNPMPolly '-passes=polly-custom<import-jscop;codegen>' -polly-import-jscop-postfix=pow2 -S < %s | FileCheck %s -check-prefix=POW2`; check prefixes `CHECK`, `POW2`, `RUN`. In a full build this report source participates through the Polly lit configuration rather than a compiled library target.
