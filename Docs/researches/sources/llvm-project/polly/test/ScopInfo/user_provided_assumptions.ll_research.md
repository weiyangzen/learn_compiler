# Research: sources/llvm-project/polly/test/ScopInfo/user_provided_assumptions.ll

## Purpose
This LLVM IR lit test exercises user-provided assumptions and context propagation into Polly SCoP domains in the `polly-custom<scops>` SCoPInfo pipeline. It prints Polly SCoP analysis and uses FileCheck to pin modeled domains, contexts, statements, and memory accesses.

## Important APIs/Data Structures
Defined functions: `valid`. Declared external symbols/intrinsics: `llvm.assume`, `printf`. Important IR blocks include `entry`, `entry.split`, `if.then`, `if.end`, `for.cond`, `for.cond.19`, `for.body.22`, `for.end`, `if.then.34`, `for.inc.36`, plus 1 more. Comparison predicates under test include `sge`, `eq`, `slt`, `sgt`. Cast/width operations include `sext`. Core IR operations include `sub nsw`, `call`, `add nsw`, `br`, `store`, `phi`, `mul nsw`, `getelementptr`, `load`, `add nuw`.

## Control Flow
Control starts in `entry` and proceeds through 11 named basic block(s), with branch, phi, load/store, and comparison instructions forming the SCoP candidate region. The checked output focuses on `Assumed Context`, `Invalid Context`, `remark:`, so changes to loop bounds, branch predicates, or value widths can change Polly domain construction. Loop-like blocks and induction values are central to the modeled schedule and access relations. Calls to `llvm.assume` inject path or parameter facts that Polly must decide whether to add to the assumed context.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes `polly-custom<scops>`, and FileCheck. Polly options in scope are `-polly-print-scops`. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 2 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly -pass-remarks-analysis=polly-scops '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`, `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s --check-prefix=SCOP`. There are 14 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
