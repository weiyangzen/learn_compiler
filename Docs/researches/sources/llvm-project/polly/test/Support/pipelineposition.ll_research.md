# Research: sources/llvm-project/polly/test/Support/pipelineposition.ll

## Purpose
This LLVM IR lit test exercises Polly support plumbing for plugin loading, pipeline wiring, dumps, debug output, or option forwarding. The IR is intentionally small so the RUN line can validate Polly driver, pass-manager, or diagnostic support behavior.

## Important APIs/Data Structures
Defined functions: `callee`, `caller`. Important IR blocks include `entry`, `for`, `inc`, `exit`, `return`. Comparison predicates under test include `slt`. Core IR operations include `br`, `phi`, `getelementptr`, `store`, `add nuw`, `call`.

## Control Flow
Control starts in `entry` and proceeds through 5 named basic block(s), with branch, phi, load/store, and comparison instructions forming the SCoP candidate region. The checked output focuses on no explicit FileCheck patterns, so changes to loop bounds, branch predicates, or value widths can change Polly domain construction. Loop-like blocks and induction values are central to the modeled schedule and access relations.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes from the RUN line, and FileCheck. Polly options in scope are `-polly-position=early`, `-polly-print-scops`, `-polly-run-inliner`, `-polly-position=before-vectorizer`. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 3 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly -O3 -polly -polly-position=early                    -disable-output -polly-print-scops < %s 2>&1 | FileCheck %s --check-prefix=NOINLINE`, `opt %loadNPMPolly -O3 -polly -polly-position=early -polly-run-inliner -disable-output -polly-print-scops < %s 2>&1 | FileCheck %s --check-prefix=INLINED1`, `opt %loadNPMPolly -O3 -polly -polly-position=before-vectorizer        -disable-output -polly-print-scops < %s 2>&1 | FileCheck %s --check-prefix=INLINED3`. There are 0 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
