# Research: sources/llvm-project/polly/test/CodeGen/LoopParallelMD/single_loop_param_parallel.ll

## Purpose
Compares sequential and parallel metadata output for parameterized single-loop SCoPs under Polly parallel detection.

## Important APIs/Data Structures
The fixture defines defined function(s): `test-one`, `test-two`; global object(s): `A`; IR constructs: phi nodes; GEP address arithmetic; loads; stores; branches; integer comparisons.; metadata/intrinsics: loop metadata; access-group metadata; LLVM memory intrinsics; llvm.access.group; llvm.loop; llvm.mem.parallel_loop_access. The test data structures are LLVM IR basic blocks, SSA values, Polly SCoP statements, and any metadata or check directives embedded in this file.

## Control Flow
The test enters through `test-one`, `test-two` then executes loop-shaped basic blocks that Polly recognizes as candidate SCoP regions and the Polly pipeline rewrites or verifies the SCoP without requiring a standalone executable. Branches, PHIs, and memory operations in the fixture form the reduced control-flow shape that Polly must analyze and regenerate.

## Dependencies
lit RUN tooling: `opt`, `FileCheck` Polly pass coverage: AST generation; SCoP detection; default Polly pipeline without default opts. important flags: parallel-loop AST detection. FileCheck prefixes: `PARALLEL`, `RUN`, `SEQUENTIAL-LABEL`, `SEQUENTIAL-NOT`. The file relies on lit substitutions such as `%s` and `%loadNPMPolly` supplied by the Polly test configuration.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` command(s) and with LLVM `opt` by loading `%loadNPMPolly`. The `FileCheck` assertions document the expected transformed IR, metadata, AST, diagnostics, or statistics. It also guards metadata contracts consumed by later LLVM loop/vector passes.

## Risks
PHI nodes and scalar escapes can lose dominance or value mapping during outlining.

## Test/Build Signals
The direct test signal comes from `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s -check-prefix=SEQUENTIAL`; `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-ast-detect-parallel -S < %s | FileCheck %s -check-prefix=PARALLEL`; check prefixes `PARALLEL`, `RUN`, `SEQUENTIAL-LABEL`, `SEQUENTIAL-NOT`. In a full build this report source participates through the Polly lit configuration rather than a compiled library target.
