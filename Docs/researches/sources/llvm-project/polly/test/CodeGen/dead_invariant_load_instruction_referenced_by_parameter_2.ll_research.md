# Research: sources/llvm-project/polly/test/CodeGen/dead_invariant_load_instruction_referenced_by_parameter_2.ll

## Purpose
Tests referenced values crossing outlined OpenMP boundaries using a reduced Polly CodeGen LLVM IR fixture.

## Important APIs/Data Structures
The fixture defines defined function(s): `FORMAT3_4`; external declaration(s): `BYTES_TO_BITS`; global object(s): `REGISTER`; IR constructs: phi nodes; GEP address arithmetic; loads; branches; integer comparisons; stack allocations; calls. The test data structures are LLVM IR basic blocks, SSA values, Polly SCoP statements, and any metadata or check directives embedded in this file.

## Control Flow
The test enters through `FORMAT3_4` then executes loop-shaped basic blocks that Polly recognizes as candidate SCoP regions and the Polly pipeline rewrites or verifies the SCoP without requiring a standalone executable. Branches, PHIs, and memory operations in the fixture form the reduced control-flow shape that Polly must analyze and regenerate.

## Dependencies
lit RUN tooling: `opt` Polly pass coverage: default Polly pipeline without default opts. FileCheck prefixes: `RUN`. The file relies on lit substitutions such as `%s` and `%loadNPMPolly` supplied by the Polly test configuration.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` command(s) and with LLVM `opt` by loading `%loadNPMPolly`. The absence of `FileCheck` means the test is primarily a crash, verifier, or successful-pipeline regression.

## Risks
PHI nodes and scalar escapes can lose dominance or value mapping during outlining.

## Test/Build Signals
The direct test signal comes from `opt %loadNPMPolly '-passes=polly<no-default-opts>' < %s`; check prefixes `RUN`. In a full build this report source participates through the Polly lit configuration rather than a compiled library target.
