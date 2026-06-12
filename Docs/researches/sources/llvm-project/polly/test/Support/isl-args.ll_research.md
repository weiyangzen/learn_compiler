# Research: sources/llvm-project/polly/test/Support/isl-args.ll

## Purpose
This LLVM IR lit test exercises Polly support plumbing for plugin loading, pipeline wiring, dumps, debug output, or option forwarding. The IR is intentionally small so the RUN line can validate Polly driver, pass-manager, or diagnostic support behavior.

## Important APIs/Data Structures
Defined functions: `foo_1d`. Important IR blocks include `bb`, `bb1`, `bb2`, `bb6`, `bb8`. Comparison predicates under test include `ne`. Core IR operations include `br`, `phi`, `getelementptr`, `load`, `store`, `add nuw`.

## Control Flow
Control starts in `bb` and proceeds through 5 named basic block(s), with branch, phi, load/store, and comparison instructions forming the SCoP candidate region. The checked output focuses on no explicit FileCheck patterns, so changes to loop bounds, branch predicates, or value widths can change Polly domain construction.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes `polly-custom<scops>`, and FileCheck. Polly options in scope are `-polly-print-scops`, `-polly-isl-arg=-V`, `-polly-isl-arg=-h`, `-polly-isl-arg=-asdf`, `-polly-isl-arg=--schedule-algorithm=feautrier`. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 4 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output -polly-isl-arg=-V < %s | FileCheck %s -match-full-lines --check-prefix=VERSION`, `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output -polly-isl-arg=-h < %s | FileCheck %s -match-full-lines --check-prefix=HELP`, `not opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output -polly-isl-arg=-asdf < %s 2>&1 | FileCheck %s -match-full-lines --check-prefix=UNKNOWN`, plus 1 more. There are 0 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
