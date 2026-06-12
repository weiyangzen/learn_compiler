# Research: sources/llvm-project/polly/test/CodeGen/OpenMP/reference_latest.ll

## Purpose
Tests referenced values crossing outlined OpenMP boundaries in Polly OpenMP-parallel code generation using a reduced LLVM IR fixture.

## Important APIs/Data Structures
The fixture defines defined function(s): `reference_latest`; IR constructs: phi nodes; GEP address arithmetic; loads; stores; branches; integer comparisons; sign extension; truncation; stack allocations. The test data structures are LLVM IR basic blocks, SSA values, Polly SCoP statements, and any metadata or check directives embedded in this file.

## Control Flow
The test enters through `reference_latest` then executes loop-shaped basic blocks that Polly recognizes as candidate SCoP regions and the RUN lines force or request parallel lowering so loop bounds and referenced values are passed into outlined OpenMP regions. Branches, PHIs, and memory operations in the fixture form the reduced control-flow shape that Polly must analyze and regenerate.

## Dependencies
lit RUN tooling: `opt`, `FileCheck` Polly pass coverage: Polly code generation; DeLICM; IR simplification. important flags: OpenMP-parallel code generation. FileCheck prefixes: `CHECK`, `CHECK-LABEL`, `CHECK-NEXT`, `RUN`. The file relies on lit substitutions such as `%s` and `%loadNPMPolly` supplied by the Polly test configuration.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` command(s) and with LLVM `opt` by loading `%loadNPMPolly`. The `FileCheck` assertions document the expected transformed IR, metadata, AST, diagnostics, or statistics. Within the suite it protects the contract between Polly schedule generation and OpenMP runtime/outlining codegen.

## Risks
casts and width changes can break generated SCEV/access expressions; PHI nodes and scalar escapes can lose dominance or value mapping during outlining; outlined OpenMP functions must receive every referenced outer value with the correct type and latest SSA value.

## Test/Build Signals
The direct test signal comes from `opt %loadNPMPolly '-passes=polly<no-default-opts;delicm;simplify>' -polly-parallel -S < %s | FileCheck %s`; check prefixes `CHECK`, `CHECK-LABEL`, `CHECK-NEXT`, `RUN`. In a full build this report source participates through the Polly lit configuration rather than a compiled library target.
