# Research: sources/llvm-project/polly/test/CodeGen/MemAccess/create_arrays_heap.ll

## Purpose
Tests Polly JScop import and code generation for memory access modeling, including access functions, element types, alignment, and generated array references in Polly memory-access import/codegen using a reduced LLVM IR fixture.

## Important APIs/Data Structures
The fixture defines defined function(s): `create_arrays_heap`; IR constructs: phi nodes; GEP address arithmetic; loads; stores; branches; integer comparisons; calls. The test data structures are LLVM IR basic blocks, SSA values, Polly SCoP statements, and any metadata or check directives embedded in this file.

## Control Flow
The test enters through `create_arrays_heap` then executes loop-shaped basic blocks that Polly recognizes as candidate SCoP regions with generated `polly.start` / `polly.exiting` style blocks checked after transformation and imported JScop scheduling/access information drives the transformed memory references. Branches, PHIs, and memory operations in the fixture form the reduced control-flow shape that Polly must analyze and regenerate.

## Dependencies
lit RUN tooling: `opt`, `FileCheck` Polly pass coverage: JScop import; Polly code generation; AST generation. important flags: basic-block statement granularity. FileCheck prefixes: `CHECK`, `CODEGEN`, `RUN`. The file relies on lit substitutions such as `%s` and `%loadNPMPolly` supplied by the Polly test configuration.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` command(s) and with LLVM `opt` by loading `%loadNPMPolly`. The `FileCheck` assertions document the expected transformed IR, metadata, AST, diagnostics, or statistics. Within the suite it sits on the JScop import/memory-access boundary, so it protects how Polly maps access relations back to LLVM addresses.

## Risks
PHI nodes and scalar escapes can lose dominance or value mapping during outlining; imported access relations must match LLVM pointer types, alignments, and dimensions.

## Test/Build Signals
The direct test signal comes from `opt %loadNPMPolly -polly-stmt-granularity=bb -polly-print-scops '-passes=polly-custom<import-jscop>' -polly-print-import-jscop -polly-import-jscop-postfix=transformed -disable-output < %s | FileCheck %s`; `opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<import-jscop;codegen>' -polly-import-jscop-postfix=transformed -S < %s | FileCheck %s --check-prefix=CODEGEN`; check prefixes `CHECK`, `CODEGEN`, `RUN`. In a full build this report source participates through the Polly lit configuration rather than a compiled library target.
