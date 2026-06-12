# Research: sources/llvm-project/polly/test/CodeGen/OpenMP/recomputed-srem.ll

## Purpose
Tests Polly OpenMP-parallel code generation, including outlined subfunction arguments, runtime calls, loop bounds, references to outer values, and metadata in Polly OpenMP-parallel code generation using a reduced LLVM IR fixture.

## Important APIs/Data Structures
The fixture defines defined function(s): `dmxpy`; IR constructs: phi nodes; GEP address arithmetic; loads; stores; branches; integer comparisons; signed remainder; sign extension; truncation. The test data structures are LLVM IR basic blocks, SSA values, Polly SCoP statements, and any metadata or check directives embedded in this file.

## Control Flow
The test enters through `dmxpy` then executes loop-shaped basic blocks that Polly recognizes as candidate SCoP regions and the RUN lines force or request parallel lowering so loop bounds and referenced values are passed into outlined OpenMP regions. Branches, PHIs, and memory operations in the fixture form the reduced control-flow shape that Polly must analyze and regenerate.

## Dependencies
lit RUN tooling: `opt`, `FileCheck` Polly pass coverage: default Polly pipeline without default opts. important flags: forced OpenMP-parallel lowering; OpenMP-parallel code generation; basic-block statement granularity. FileCheck prefixes: `CHECK`, `CHECK-NEXT`, `RUN`. The file relies on lit substitutions such as `%s` and `%loadNPMPolly` supplied by the Polly test configuration.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` command(s) and with LLVM `opt` by loading `%loadNPMPolly`. The `FileCheck` assertions document the expected transformed IR, metadata, AST, diagnostics, or statistics. Within the suite it protects the contract between Polly schedule generation and OpenMP runtime/outlining codegen.

## Risks
division and remainder expressions can be misexpanded when signs, floors, or parameter ranges are mishandled; casts and width changes can break generated SCEV/access expressions; PHI nodes and scalar escapes can lose dominance or value mapping during outlining; outlined OpenMP functions must receive every referenced outer value with the correct type and latest SSA value.

## Test/Build Signals
The direct test signal comes from `opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly<no-default-opts>' -polly-parallel -polly-parallel-force -S < %s | FileCheck %s`; check prefixes `CHECK`, `CHECK-NEXT`, `RUN`. In a full build this report source participates through the Polly lit configuration rather than a compiled library target.
