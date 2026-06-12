# Research: sources/llvm-project/polly/test/ScopInfo/unnamed_nonaffine.ll

## Purpose
This LLVM IR lit test exercises the Polly regression scenario named `unnamed_nonaffine` in the `polly-custom<scops>` SCoPInfo pipeline. It prints Polly SCoP analysis and uses FileCheck to pin modeled domains, contexts, statements, and memory accesses.

## Important APIs/Data Structures
Defined functions: `f`. Important IR blocks include `bb`, `bb1`, `bb2`, `bb3`, `bb4`, `bb7`, `bb8`, `bb10`, `bb15`, `bb18`, plus 2 more. Comparison predicates under test include `ne`, `slt`, `sgt`, `eq`. Cast/width operations include `sext`. Core IR operations include `br`, `phi`, `mul nsw`, `getelementptr`, `load`, `store`, `add nuw`.

## Control Flow
Control starts in `bb` and proceeds through 12 named basic block(s), with branch, phi, load/store, and comparison instructions forming the SCoP candidate region. The checked output focuses on `Statements`, `Domain`, `Schedule`, `MustWriteAccess`, `ReadAccess`, `MayWriteAccess`, `Arrays`, so changes to loop bounds, branch predicates, or value widths can change Polly domain construction.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes `polly-custom<scops>`, and FileCheck. Polly options in scope are `-polly-allow-nonaffine`, `-polly-use-llvm-names=true`, `-polly-print-scops`, `-polly-use-llvm-names=false`. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 2 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model. Non-affine regions are sensitive because Polly must preserve a conservative boundary between affine modeling and unanalyzable subregions.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly -polly-allow-nonaffine -polly-use-llvm-names=true '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`, `opt %loadNPMPolly -polly-allow-nonaffine -polly-use-llvm-names=false '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s -check-prefix=UNNAMED`. There are 72 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
