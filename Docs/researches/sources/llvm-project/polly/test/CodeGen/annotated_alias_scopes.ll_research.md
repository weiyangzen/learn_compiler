# Research: sources/llvm-project/polly/test/CodeGen/annotated_alias_scopes.ll

## Purpose
Tests alias checks or alias metadata using a reduced Polly CodeGen LLVM IR fixture.

## Important APIs/Data Structures
The fixture defines defined function(s): `jd`; IR constructs: phi nodes; GEP address arithmetic; loads; stores; branches; integer comparisons.; metadata/intrinsics: alias-scope metadata; noalias metadata; alias.scope; noalias; 12 numbered metadata nodes. The test data structures are LLVM IR basic blocks, SSA values, Polly SCoP statements, and any metadata or check directives embedded in this file.

## Control Flow
The test enters through `jd` then executes loop-shaped basic blocks that Polly recognizes as candidate SCoP regions and the Polly pipeline rewrites or verifies the SCoP without requiring a standalone executable. Branches, PHIs, and memory operations in the fixture form the reduced control-flow shape that Polly must analyze and regenerate.

## Dependencies
lit RUN tooling: `opt`, `FileCheck` Polly pass coverage: AST generation; default Polly pipeline without default opts. FileCheck prefixes: `RUN`, `SCOPES`, `SCOPES-LABEL`. The file relies on lit substitutions such as `%s` and `%loadNPMPolly` supplied by the Polly test configuration.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` command(s) and with LLVM `opt` by loading `%loadNPMPolly`. The `FileCheck` assertions document the expected transformed IR, metadata, AST, diagnostics, or statistics.

## Risks
PHI nodes and scalar escapes can lose dominance or value mapping during outlining; alias metadata/check generation can become unsound when base pointers or element types differ.

## Test/Build Signals
The direct test signal comes from `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S < %s | FileCheck %s --check-prefix=SCOPES`; check prefixes `RUN`, `SCOPES`, `SCOPES-LABEL`. In a full build this report source participates through the Polly lit configuration rather than a compiled library target.
