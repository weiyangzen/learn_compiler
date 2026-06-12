# Research: sources/llvm-project/polly/test/CodeGen/RuntimeDebugBuilder/combine_different_values.ll

## Purpose
Exercises Polly runtime debug printing when different scalar and memory values are combined in generated code.

## Important APIs/Data Structures
The fixture defines defined function(s): `foo`, `main`; IR constructs: phi nodes; GEP address arithmetic; loads; stores; branches; integer comparisons; sign extension; truncation; stack allocations; calls.; metadata/intrinsics: alias-scope metadata; noalias metadata; alias.scope; noalias. The test data structures are LLVM IR basic blocks, SSA values, Polly SCoP statements, and any metadata or check directives embedded in this file.

## Control Flow
The test enters through `foo`, `main` and the Polly pipeline rewrites or verifies the SCoP without requiring a standalone executable. Branches, PHIs, and memory operations in the fixture form the reduced control-flow shape that Polly must analyze and regenerate.

## Dependencies
lit RUN tooling: `opt`, `FileCheck` Polly pass coverage: Polly code generation; default Polly pipeline without default opts. important flags: alias checks suppressed or widened; runtime debug-print injection. FileCheck prefixes: `CHECK`, `RUN`. The file relies on lit substitutions such as `%s` and `%loadNPMPolly` supplied by the Polly test configuration.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` command(s) and with LLVM `opt` by loading `%loadNPMPolly`. The `FileCheck` assertions document the expected transformed IR, metadata, AST, diagnostics, or statistics. It covers instrumentation emitted for runtime debugging rather than only optimized loop bodies.

## Risks
casts and width changes can break generated SCEV/access expressions; PHI nodes and scalar escapes can lose dominance or value mapping during outlining; debug metadata can be dropped or accidentally mutated by generated control flow; alias metadata/check generation can become unsound when base pointers or element types differ.

## Test/Build Signals
The direct test signal comes from `opt %loadNPMPolly '-passes=polly<no-default-opts>' -S -polly-codegen-add-debug-printing -polly-ignore-aliasing < %s | FileCheck %s`; check prefixes `CHECK`, `RUN`. In a full build this report source participates through the Polly lit configuration rather than a compiled library target.
