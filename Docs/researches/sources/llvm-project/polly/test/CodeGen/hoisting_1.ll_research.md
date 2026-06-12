# Research: sources/llvm-project/polly/test/CodeGen/hoisting_1.ll

## Purpose
Tests invariant-load hoisting using a reduced Polly CodeGen LLVM IR fixture.

## Important APIs/Data Structures
The fixture defines defined function(s): `foo`; IR constructs: GEP address arithmetic; loads; stores; branches.; metadata/intrinsics: OpenMP runtime calls or outlined regions; llvm.ident; tbaa; 12 numbered metadata nodes. The test data structures are LLVM IR basic blocks, SSA values, Polly SCoP statements, and any metadata or check directives embedded in this file.

## Control Flow
The test enters through `foo` and the Polly pipeline rewrites or verifies the SCoP without requiring a standalone executable. Branches, PHIs, and memory operations in the fixture form the reduced control-flow shape that Polly must analyze and regenerate.

## Dependencies
lit RUN tooling: `opt` Polly pass coverage: default Polly pipeline without default opts. important flags: mixed element-type access handling. FileCheck prefixes: `RUN`. The file relies on lit substitutions such as `%s` and `%loadNPMPolly` supplied by the Polly test configuration.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` command(s) and with LLVM `opt` by loading `%loadNPMPolly`. The absence of `FileCheck` means the test is primarily a crash, verifier, or successful-pipeline regression.

## Risks
the main risk is a regression that still passes parsing but crashes Polly or produces invalid verifier state.

## Test/Build Signals
The direct test signal comes from `opt %loadNPMPolly -aa-pipeline=tbaa '-passes=polly<no-default-opts>' -polly-allow-differing-element-types -disable-output %s`; check prefixes `RUN`; successful execution is the signal because output is disabled. In a full build this report source participates through the Polly lit configuration rather than a compiled library target.
