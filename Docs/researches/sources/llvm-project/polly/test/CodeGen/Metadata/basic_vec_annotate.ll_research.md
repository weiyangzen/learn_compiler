# Research: sources/llvm-project/polly/test/CodeGen/Metadata/basic_vec_annotate.ll

## Purpose
Tests Polly vectorization metadata annotation on a basic generated loop.

## Important APIs/Data Structures
The fixture defines defined function(s): `add`; IR constructs: phi nodes; GEP address arithmetic; loads; stores; branches; integer comparisons; zero extension.; metadata/intrinsics: loop metadata; llvm.loop; 2 numbered metadata nodes. The test data structures are LLVM IR basic blocks, SSA values, Polly SCoP statements, and any metadata or check directives embedded in this file.

## Control Flow
The test enters through `add` then executes loop-shaped basic blocks that Polly recognizes as candidate SCoP regions and the Polly pipeline rewrites or verifies the SCoP without requiring a standalone executable. Branches, PHIs, and memory operations in the fixture form the reduced control-flow shape that Polly must analyze and regenerate.

## Dependencies
lit RUN tooling: `opt`, `FileCheck`, `not` Polly pass coverage: default Polly pipeline without default opts. important flags: vectorization metadata annotation. FileCheck prefixes: `CHECK`, `RUN`. The file relies on lit substitutions such as `%s` and `%loadNPMPolly` supplied by the Polly test configuration.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` command(s) and with LLVM `opt` by loading `%loadNPMPolly`. The `FileCheck` assertions document the expected transformed IR, metadata, AST, diagnostics, or statistics.

## Risks
casts and width changes can break generated SCEV/access expressions; PHI nodes and scalar escapes can lose dominance or value mapping during outlining.

## Test/Build Signals
The direct test signal comes from `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' -polly-annotate-metadata-vectorize < %s | FileCheck %s`; check prefixes `CHECK`, `RUN`. In a full build this report source participates through the Polly lit configuration rather than a compiled library target.
