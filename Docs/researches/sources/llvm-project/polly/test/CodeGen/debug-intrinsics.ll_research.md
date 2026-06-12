# Research: sources/llvm-project/polly/test/CodeGen/debug-intrinsics.ll

## Purpose
Tests debug intrinsics and locations using a reduced Polly CodeGen LLVM IR fixture.

## Important APIs/Data Structures
The fixture defines defined function(s): `foo`; external declaration(s): `llvm.dbg.declare`, `llvm.dbg.value`; IR constructs: phi nodes; GEP address arithmetic; stores; branches; integer comparisons; calls.; metadata/intrinsics: debug locations; debug intrinsics; OpenMP runtime calls or outlined regions; DIBasicType; DICompileUnit; DIDerivedType; DIExpression; DIFile; DILexicalBlock; DILocalVariable; DILocation; 22 numbered metadata nodes. The test data structures are LLVM IR basic blocks, SSA values, Polly SCoP statements, and any metadata or check directives embedded in this file.

## Control Flow
The test enters through `foo` then executes loop-shaped basic blocks that Polly recognizes as candidate SCoP regions and the Polly pipeline rewrites or verifies the SCoP without requiring a standalone executable. Branches, PHIs, and memory operations in the fixture form the reduced control-flow shape that Polly must analyze and regenerate.

## Dependencies
lit RUN tooling: `opt`, `FileCheck` Polly pass coverage: default Polly pipeline without default opts. FileCheck prefixes: `CHECK`, `CHECK-NOT`, `RUN`. The file relies on lit substitutions such as `%s` and `%loadNPMPolly` supplied by the Polly test configuration.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` command(s) and with LLVM `opt` by loading `%loadNPMPolly`. The `FileCheck` assertions document the expected transformed IR, metadata, AST, diagnostics, or statistics.

## Risks
PHI nodes and scalar escapes can lose dominance or value mapping during outlining; debug metadata can be dropped or accidentally mutated by generated control flow.

## Test/Build Signals
The direct test signal comes from `opt %loadNPMPolly -polly-analyze-read-only-scalars=false '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`; `opt %loadNPMPolly -polly-analyze-read-only-scalars=true '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`; check prefixes `CHECK`, `CHECK-NOT`, `RUN`. In a full build this report source participates through the Polly lit configuration rather than a compiled library target.
