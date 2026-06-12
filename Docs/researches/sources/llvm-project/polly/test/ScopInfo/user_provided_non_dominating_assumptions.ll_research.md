# Research: sources/llvm-project/polly/test/ScopInfo/user_provided_non_dominating_assumptions.ll

## Purpose
This LLVM IR lit test exercises user-provided assumptions and context propagation into Polly SCoP domains in the `polly-custom<scops>` SCoPInfo pipeline. It prints Polly SCoP analysis and uses FileCheck to pin modeled domains, contexts, statements, and memory accesses.

## Important APIs/Data Structures
Defined functions: `f`. Declared external symbols/intrinsics: `llvm.assume`. Important IR blocks include `entry`, `for.cond`, `for.body`, `for.cond.2`, `for.body.4`, `for.inc`, `for.end`, `for.inc.15`, `for.end.17`. Comparison predicates under test include `slt`, `sgt`, `eq`. Cast/width operations include `zext`, `sext`. Core IR operations include `br`, `phi`, `call`, `mul nsw`, `add nsw`, `getelementptr`, `load`, `store`, `add nuw`.

## Control Flow
Control starts in `entry` and proceeds through 9 named basic block(s), with branch, phi, load/store, and comparison instructions forming the SCoP candidate region. The checked output focuses on `remark:`, so changes to loop bounds, branch predicates, or value widths can change Polly domain construction. Loop-like blocks and induction values are central to the modeled schedule and access relations. Calls to `llvm.assume` inject path or parameter facts that Polly must decide whether to add to the assumed context.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes `polly-custom<scops>`, and FileCheck. Polly options in scope are `-polly-print-scops`, `-polly-precise-inbounds`. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 3 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly -pass-remarks-analysis=polly-scops '-passes=polly-custom<scops>' -polly-print-scops -polly-precise-inbounds -disable-output < %s 2>&1 | FileCheck %s`, `opt %loadNPMPolly -pass-remarks-analysis=polly-scops '-passes=polly-custom<scops>' -polly-print-scops -polly-precise-inbounds -disable-output -pass-remarks-output=%t.yaml < %s 2>&1`, `cat %t.yaml | FileCheck -check-prefix=YAML %s`. There are 4 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
