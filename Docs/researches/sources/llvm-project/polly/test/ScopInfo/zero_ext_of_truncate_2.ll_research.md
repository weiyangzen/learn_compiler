# Research: sources/llvm-project/polly/test/ScopInfo/zero_ext_of_truncate_2.ll

## Purpose
This LLVM IR lit test exercises integer truncation, zero-extension, and bit-width normalization in SCoP parameter/access modeling in the `polly-custom<scops>` SCoPInfo pipeline. It prints Polly SCoP analysis and uses FileCheck to pin modeled domains, contexts, statements, and memory accesses.

## Important APIs/Data Structures
Defined functions: `f`. Important IR blocks include `entry`, `for.cond`, `for.body`, `if.then`, `if.end`, `for.inc`, `for.end`. Comparison predicates under test include `ne`, `ult`. Cast/width operations include `trunc`, `zext`. Core IR operations include `load`, `br`, `phi`, `getelementptr`, `store`, `add nuw`.

## Control Flow
Control starts in `entry` and proceeds through 7 named basic block(s), with branch, phi, load/store, and comparison instructions forming the SCoP candidate region. The checked output focuses on `Domain`, `Assumed Context`, `Invalid Context`, so changes to loop bounds, branch predicates, or value widths can change Polly domain construction. Loop-like blocks and induction values are central to the modeled schedule and access relations.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes `polly-custom<scops>`, and FileCheck. Polly options in scope are `-polly-invariant-load-hoisting=true`, `-polly-print-scops`. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 1 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly -polly-invariant-load-hoisting=true '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`. There are 10 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
