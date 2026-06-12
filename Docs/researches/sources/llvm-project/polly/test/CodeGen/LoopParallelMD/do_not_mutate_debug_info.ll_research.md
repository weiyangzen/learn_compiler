# Research: sources/llvm-project/polly/test/CodeGen/LoopParallelMD/do_not_mutate_debug_info.ll

## Purpose
Regression test for loop-parallel metadata generation that ensures debug intrinsic metadata is not mutated while Polly annotates generated loops.

## Important APIs/Data Structures
The fixture defines defined function(s): `foo`; external declaration(s): `llvm.dbg.value`; global object(s): `A`; IR constructs: phi nodes; GEP address arithmetic; loads; stores; branches; integer comparisons; calls.; metadata/intrinsics: debug locations; debug intrinsics; OpenMP runtime calls or outlined regions; DIBasicType; DICompileUnit; DIDerivedType; DIExpression; DIFile; DIGlobalVariable; DIGlobalVariableExpression; DILexicalBlock; 32 numbered metadata nodes. The test data structures are LLVM IR basic blocks, SSA values, Polly SCoP statements, and any metadata or check directives embedded in this file.

## Control Flow
The test enters through `foo` then executes loop-shaped basic blocks that Polly recognizes as candidate SCoP regions and the Polly pipeline rewrites or verifies the SCoP without requiring a standalone executable. Branches, PHIs, and memory operations in the fixture form the reduced control-flow shape that Polly must analyze and regenerate.

## Dependencies
lit RUN tooling: `opt`, `FileCheck` Polly pass coverage: AST generation; SCoP detection; default Polly pipeline without default opts. important flags: parallel-loop AST detection. FileCheck prefixes: `CHECK-NOT`, `RUN`. The file relies on lit substitutions such as `%s` and `%loadNPMPolly` supplied by the Polly test configuration.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` command(s) and with LLVM `opt` by loading `%loadNPMPolly`. The `FileCheck` assertions document the expected transformed IR, metadata, AST, diagnostics, or statistics. It also guards metadata contracts consumed by later LLVM loop/vector passes.

## Risks
PHI nodes and scalar escapes can lose dominance or value mapping during outlining; debug metadata can be dropped or accidentally mutated by generated control flow.

## Test/Build Signals
The direct test signal comes from `opt %loadNPMPolly -S -polly '-passes=polly<no-default-opts>' -polly-ast-detect-parallel < %s | FileCheck %s`; check prefixes `CHECK-NOT`, `RUN`. In a full build this report source participates through the Polly lit configuration rather than a compiled library target.
