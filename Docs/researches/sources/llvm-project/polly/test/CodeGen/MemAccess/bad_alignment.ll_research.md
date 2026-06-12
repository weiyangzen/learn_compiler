# Research: sources/llvm-project/polly/test/CodeGen/MemAccess/bad_alignment.ll

## Purpose
Tests alignment-sensitive accesses in Polly memory-access import/codegen using a reduced LLVM IR fixture.

## Important APIs/Data Structures
The fixture defines defined function(s): `bad_alignment`; IR constructs: phi nodes; GEP address arithmetic; stores; branches; integer comparisons; truncation. The test data structures are LLVM IR basic blocks, SSA values, Polly SCoP statements, and any metadata or check directives embedded in this file.

## Control Flow
The test enters through `bad_alignment` then executes loop-shaped basic blocks that Polly recognizes as candidate SCoP regions and imported JScop scheduling/access information drives the transformed memory references. Branches, PHIs, and memory operations in the fixture form the reduced control-flow shape that Polly must analyze and regenerate.

## Dependencies
lit RUN tooling: `opt`, `FileCheck`, `not` Polly pass coverage: JScop import. FileCheck prefixes: `CHECK`, `RUN`. The file relies on lit substitutions such as `%s` and `%loadNPMPolly` supplied by the Polly test configuration.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` command(s) and with LLVM `opt` by loading `%loadNPMPolly`. The `FileCheck` assertions document the expected transformed IR, metadata, AST, diagnostics, or statistics. Within the suite it sits on the JScop import/memory-access boundary, so it protects how Polly maps access relations back to LLVM addresses.

## Risks
casts and width changes can break generated SCEV/access expressions; PHI nodes and scalar escapes can lose dominance or value mapping during outlining; imported access relations must match LLVM pointer types, alignments, and dimensions.

## Test/Build Signals
The direct test signal comes from `not --crash opt %loadNPMPolly '-passes=polly-custom<import-jscop>' -disable-output 2>&1 < %s | FileCheck %s`; check prefixes `CHECK`, `RUN`; the test expects a crash/diagnostic path wrapped by `not --crash`. In a full build this report source participates through the Polly lit configuration rather than a compiled library target.
