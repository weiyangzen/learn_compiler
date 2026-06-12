# Research: sources/llvm-project/polly/test/CodeGen/OpenMP/reference-preceeding-loop.ll

## Purpose
Tests referenced values crossing outlined OpenMP boundaries in Polly OpenMP-parallel code generation using a reduced LLVM IR fixture.

## Important APIs/Data Structures
The fixture defines defined function(s): `update_model`; global object(s): `cum_freq`; IR constructs: phi nodes; GEP address arithmetic; stores; branches; integer comparisons.; metadata/intrinsics: OpenMP runtime calls or outlined regions. The test data structures are LLVM IR basic blocks, SSA values, Polly SCoP statements, and any metadata or check directives embedded in this file.

## Control Flow
The test enters through `update_model` then executes loop-shaped basic blocks that Polly recognizes as candidate SCoP regions and the RUN lines force or request parallel lowering so loop bounds and referenced values are passed into outlined OpenMP regions. Branches, PHIs, and memory operations in the fixture form the reduced control-flow shape that Polly must analyze and regenerate.

## Dependencies
lit RUN tooling: `opt`, `FileCheck` Polly pass coverage: AST generation; default Polly pipeline without default opts. important flags: forced OpenMP-parallel lowering; OpenMP-parallel code generation; DominatorTree verification. FileCheck prefixes: `AST`, `AST-NEXT`, `IR`, `IR-NOT`, `RUN`. The file relies on lit substitutions such as `%s` and `%loadNPMPolly` supplied by the Polly test configuration.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` command(s) and with LLVM `opt` by loading `%loadNPMPolly`. The `FileCheck` assertions document the expected transformed IR, metadata, AST, diagnostics, or statistics. Within the suite it protects the contract between Polly schedule generation and OpenMP runtime/outlining codegen.

## Risks
PHI nodes and scalar escapes can lose dominance or value mapping during outlining; outlined OpenMP functions must receive every referenced outer value with the correct type and latest SSA value.

## Test/Build Signals
The direct test signal comes from `opt %loadNPMPolly -polly-parallel -polly-parallel-force '-passes=polly-custom<ast>' -polly-print-ast -disable-output < %s | FileCheck %s -check-prefix=AST`; `opt %loadNPMPolly -polly-parallel -polly-parallel-force '-passes=polly<no-default-opts>' -S -verify-dom-info < %s | FileCheck %s -check-prefix=IR`; check prefixes `AST`, `AST-NEXT`, `IR`, `IR-NOT`, `RUN`; DominatorTree verification must pass. In a full build this report source participates through the Polly lit configuration rather than a compiled library target.
