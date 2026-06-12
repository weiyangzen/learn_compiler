# Research: sources/llvm-project/polly/test/CodeGen/20120316-InvalidCast.ll

## Purpose
Tests invalid cast regression with FileCheck coverage for generated IR using a reduced Polly CodeGen LLVM IR fixture.

## Important APIs/Data Structures
The fixture defines defined function(s): `fixup_gotos`; IR constructs: stores; branches; integer comparisons. The test data structures are LLVM IR basic blocks, SSA values, Polly SCoP statements, and any metadata or check directives embedded in this file.

## Control Flow
The test enters through `fixup_gotos` with generated `polly.start` / `polly.exiting` style blocks checked after transformation and the Polly pipeline rewrites or verifies the SCoP without requiring a standalone executable. Branches, PHIs, and memory operations in the fixture form the reduced control-flow shape that Polly must analyze and regenerate.

## Dependencies
lit RUN tooling: `opt`, `FileCheck` Polly pass coverage: AST generation; default Polly pipeline without default opts. FileCheck prefixes: `CHECK`, `RUN`. The file relies on lit substitutions such as `%s` and `%loadNPMPolly` supplied by the Polly test configuration.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` command(s) and with LLVM `opt` by loading `%loadNPMPolly`. The `FileCheck` assertions document the expected transformed IR, metadata, AST, diagnostics, or statistics.

## Risks
the main risk is a regression that still passes parsing but crashes Polly or produces invalid verifier state.

## Test/Build Signals
The direct test signal comes from `opt %loadNPMPolly -S '-passes=polly<no-default-opts>' < %s | FileCheck %s`; check prefixes `CHECK`, `RUN`. In a full build this report source participates through the Polly lit configuration rather than a compiled library target.
