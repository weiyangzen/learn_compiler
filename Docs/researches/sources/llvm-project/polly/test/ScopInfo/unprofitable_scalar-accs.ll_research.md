# Research: sources/llvm-project/polly/test/ScopInfo/unprofitable_scalar-accs.ll

## Purpose
This LLVM IR lit test exercises the Polly regression scenario named `unprofitable_scalar-accs` in the `polly-custom<scops>` SCoPInfo pipeline. It prints Polly SCoP analysis and uses FileCheck to pin modeled domains, contexts, statements, and memory accesses.

## Important APIs/Data Structures
Defined functions: `func`. Important IR blocks include `entry`, `outer.for`, `outer.inc`, `outer.exit`, `return`. Comparison predicates under test include `slt`. Core IR operations include `br`, `phi`, `getelementptr`, `load`, `store`, `add nuw`.

## Control Flow
Control starts in `entry` and proceeds through 5 named basic block(s), with branch, phi, load/store, and comparison instructions forming the SCoP candidate region. The checked output focuses on `Statements`, `Domain`, `Schedule`, `MustWriteAccess`, `ReadAccess`, so changes to loop bounds, branch predicates, or value widths can change Polly domain construction.

## Dependencies
The test depends on LLVM `opt`, the `%loadNPMPolly` lit substitution, Polly passes `polly-custom<scops>`, and FileCheck. Polly options in scope are `-polly-stmt-granularity=bb`, `-polly-process-unprofitable=false`, `-polly-unprofitable-scalar-accs=false`, `-polly-print-detect`, `-polly-print-scops`, `-polly-unprofitable-scalar-accs=true`. The IR itself is self-contained except for declared symbols listed above.

## Integration Points
It integrates with the Polly lit suite through its `RUN:` directive(s), with 2 command variant(s). The expected output anchors Polly textual diagnostics for SCoP discovery, SCoP printing, simplification, or support behavior.

## Risks
The main risk is overfitting to printed analysis spelling: harmless formatter changes in Polly can require FileCheck updates. Semantic risks include losing signedness/width facts, accepting invalid wraparound reasoning, changing statement naming, or treating scalar and memory accesses differently from the checked model.

## Test/Build Signals
Build/test signal is lit running the RUN line(s): `opt %loadNPMPolly -polly-stmt-granularity=bb -polly-process-unprofitable=false -polly-unprofitable-scalar-accs=false '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`, `opt %loadNPMPolly -polly-stmt-granularity=bb -polly-process-unprofitable=false -polly-unprofitable-scalar-accs=true '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s --check-prefix=HEURISTIC`. There are 47 FileCheck expectation line(s), and success means Polly output matches those constraints without executing generated code.
