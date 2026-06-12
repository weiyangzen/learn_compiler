# Research: sources/llvm-project/polly/test/Support/dumpfunction.ll

## Purpose
This LLVM IR lit test exercises Polly support plumbing for plugin loading, pipeline wiring, dumps, debug output, or option forwarding. The IR is intentionally small so the RUN line can validate Polly driver, pass-manager, or diagnostic support behavior. The file comment states: New pass manager

## Important APIs/Data Structures
Defined functions: `callee`, `caller`. Declared external symbols/intrinsics: `unrelated_decl`. Important IR blocks include `entry`, `for`, `inc`, `exit`, `return`. Comparison predicates under test include `slt`. Core IR operations include `br`, `phi`, `getelementptr`, `store`, `add nuw`, `call`.

## Control Flow
Control starts in `entry` and proceeds through 5 named basic block(s), with branch, phi, load/store, and comparison instructions forming the SCoP candidate region. The checked output focuses on `FileCheck output patterns`, so changes to loop bounds, branch predicates, or value widths can change Polly domain construction.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes from the RUN line, and FileCheck. Polly options in scope are `-polly-position=before-vectorizer`, `-polly-dump-before`, `-polly-dump-after`. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 6 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model. Negative checks make accidental extra output especially visible.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly -O3 -polly -polly-position=before-vectorizer -polly-dump-before --disable-output %s`, `FileCheck --input-file=dumpfunction-callee-before.ll --check-prefix=CHECK --check-prefix=CALLEE %s`, `FileCheck --input-file=dumpfunction-caller-before.ll --check-prefix=CHECK --check-prefix=CALLER %s`, plus 3 more. There are 3 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
