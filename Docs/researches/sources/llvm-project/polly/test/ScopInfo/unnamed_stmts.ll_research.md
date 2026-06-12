# Research: sources/llvm-project/polly/test/ScopInfo/unnamed_stmts.ll

## Purpose
This LLVM IR lit test exercises the Polly regression scenario named `unnamed_stmts` in the `polly-custom<scops>` SCoPInfo pipeline. It prints Polly SCoP analysis and uses FileCheck to pin modeled domains, contexts, statements, and memory accesses.

## Important APIs/Data Structures
Defined functions: `vec3`. Important IR blocks include `.split`, `.preheader2.lr.ph`, `.preheader2`, `.lr.ph8`, `..preheader1_crit_edge`, `.preheader1`, `.preheader.lr.ph`, `._crit_edge9`, `.preheader`, `.lr.ph`, plus 2 more. Comparison predicates under test include `sgt`, `ne`. Core IR operations include `br`, `phi`, `mul nsw`, `getelementptr`, `load`, `store`, `add nuw`.

## Control Flow
Control starts in `.split` and proceeds through 12 named basic block(s), with branch, phi, load/store, and comparison instructions forming the SCoP candidate region. The checked output focuses on `Statements`, `Domain`, `Schedule`, `MustWriteAccess`, `ReadAccess`, `Arrays`, so changes to loop bounds, branch predicates, or value widths can change Polly domain construction.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes `polly-custom<scops>`, and FileCheck. Polly options in scope are `-polly-print-scops`. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 1 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`. There are 38 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
