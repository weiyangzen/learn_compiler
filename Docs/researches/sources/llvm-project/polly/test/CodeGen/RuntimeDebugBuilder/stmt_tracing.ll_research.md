# Research: sources/llvm-project/polly/test/CodeGen/RuntimeDebugBuilder/stmt_tracing.ll

## Purpose
Checks generated statement and scalar tracing instrumentation from Polly RuntimeDebugBuilder.

## Important APIs/Data Structures
The fixture defines defined function(s): `func`; IR constructs: phi nodes; GEP address arithmetic; stores; branches; integer comparisons; calls. The test data structures are LLVM IR basic blocks, SSA values, Polly SCoP statements, and any metadata or check directives embedded in this file.

## Control Flow
The test enters through `func` then executes loop-shaped basic blocks that Polly recognizes as candidate SCoP regions with generated `polly.start` / `polly.exiting` style blocks checked after transformation and the Polly pipeline rewrites or verifies the SCoP without requiring a standalone executable. Branches, PHIs, and memory operations in the fixture form the reduced control-flow shape that Polly must analyze and regenerate.

## Dependencies
lit RUN tooling: `opt`, `FileCheck` Polly pass coverage: Polly code generation; default Polly pipeline without default opts. important flags: statement tracing; scalar tracing. FileCheck prefixes: `CHECK`, `CHECK-NEXT`, `RUN`. The file relies on lit substitutions such as `%s` and `%loadNPMPolly` supplied by the Polly test configuration.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` command(s) and with LLVM `opt` by loading `%loadNPMPolly`. The `FileCheck` assertions document the expected transformed IR, metadata, AST, diagnostics, or statistics. It covers instrumentation emitted for runtime debugging rather than only optimized loop bodies.

## Risks
PHI nodes and scalar escapes can lose dominance or value mapping during outlining; debug metadata can be dropped or accidentally mutated by generated control flow.

## Test/Build Signals
The direct test signal comes from `opt %loadNPMPolly -polly-codegen-trace-stmts -polly-codegen-trace-scalars '-passes=polly<no-default-opts>' -S < %s | FileCheck %s`; check prefixes `CHECK`, `CHECK-NEXT`, `RUN`. In a full build this report source participates through the Polly lit configuration rather than a compiled library target.
