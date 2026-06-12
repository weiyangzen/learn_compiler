# Research: sources/llvm-project/polly/test/CodeGen/LoopParallelMD/loop_nest_param_parallel.ll

## Purpose
Checks that Polly can mark a parameterized loop nest as parallel when dependence analysis permits it.

## Important APIs/Data Structures
The fixture defines defined function(s): `jd`; IR constructs: phi nodes; GEP address arithmetic; stores; branches; integer comparisons; truncation.; metadata/intrinsics: loop metadata; access-group metadata; llvm.access.group; llvm.loop. The test data structures are LLVM IR basic blocks, SSA values, Polly SCoP statements, and any metadata or check directives embedded in this file.

## Control Flow
The test enters through `jd` then executes loop-shaped basic blocks that Polly recognizes as candidate SCoP regions and the Polly pipeline rewrites or verifies the SCoP without requiring a standalone executable. Branches, PHIs, and memory operations in the fixture form the reduced control-flow shape that Polly must analyze and regenerate.

## Dependencies
lit RUN tooling: `opt`, `FileCheck` Polly pass coverage: AST generation; SCoP detection; default Polly pipeline without default opts. important flags: parallel-loop AST detection. FileCheck prefixes: `CHECK-DAG`, `RUN`. The file relies on lit substitutions such as `%s` and `%loadNPMPolly` supplied by the Polly test configuration.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` command(s) and with LLVM `opt` by loading `%loadNPMPolly`. The `FileCheck` assertions document the expected transformed IR, metadata, AST, diagnostics, or statistics. It also guards metadata contracts consumed by later LLVM loop/vector passes.

## Risks
casts and width changes can break generated SCEV/access expressions; PHI nodes and scalar escapes can lose dominance or value mapping during outlining.

## Test/Build Signals
The direct test signal comes from `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-ast-detect-parallel -S < %s | FileCheck %s`; check prefixes `CHECK-DAG`, `RUN`. In a full build this report source participates through the Polly lit configuration rather than a compiled library target.
