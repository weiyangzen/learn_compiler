# Research: sources/llvm-project/polly/test/CodeGen/OpenMP/new_multidim_access.ll

## Purpose
Tests Polly OpenMP-parallel code generation, including outlined subfunction arguments, runtime calls, loop bounds, references to outer values, and metadata in Polly OpenMP-parallel code generation using a reduced LLVM IR fixture.

## Important APIs/Data Structures
The fixture defines defined function(s): `new_multidim_access`; IR constructs: phi nodes; GEP address arithmetic; loads; stores; branches; integer comparisons.; metadata/intrinsics: alias-scope metadata; noalias metadata; alias.scope; noalias. The test data structures are LLVM IR basic blocks, SSA values, Polly SCoP statements, and any metadata or check directives embedded in this file.

## Control Flow
The test enters through `new_multidim_access` and the RUN lines force or request parallel lowering so loop bounds and referenced values are passed into outlined OpenMP regions. Branches, PHIs, and memory operations in the fixture form the reduced control-flow shape that Polly must analyze and regenerate.

## Dependencies
lit RUN tooling: `opt`, `FileCheck` Polly pass coverage: JScop import; Polly code generation; AST generation. important flags: OpenMP-parallel code generation. FileCheck prefixes: `AST`, `CHECK`, `IR`, `NOTE`, `RUN`. The file relies on lit substitutions such as `%s` and `%loadNPMPolly` supplied by the Polly test configuration.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` command(s) and with LLVM `opt` by loading `%loadNPMPolly`. The `FileCheck` assertions document the expected transformed IR, metadata, AST, diagnostics, or statistics. Within the suite it protects the contract between Polly schedule generation and OpenMP runtime/outlining codegen.

## Risks
PHI nodes and scalar escapes can lose dominance or value mapping during outlining; alias metadata/check generation can become unsound when base pointers or element types differ; outlined OpenMP functions must receive every referenced outer value with the correct type and latest SSA value; imported access relations must match LLVM pointer types, alignments, and dimensions.

## Test/Build Signals
The direct test signal comes from `opt %loadNPMPolly '-passes=polly-custom<import-jscop>' -polly-print-import-jscop -disable-output < %s | FileCheck %s`; `opt %loadNPMPolly '-passes=polly-custom<import-jscop;ast>' -polly-print-ast -polly-parallel -disable-output < %s | FileCheck %s -check-prefix=AST`; `opt %loadNPMPolly '-passes=polly-custom<import-jscop;codegen>' -S -polly-parallel < %s | FileCheck %s -check-prefix=IR`; check prefixes `AST`, `CHECK`, `IR`, `NOTE`, `RUN`. In a full build this report source participates through the Polly lit configuration rather than a compiled library target.
