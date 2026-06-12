# Research: sources/llvm-project/polly/test/ScopInfo/BoundChecks/single-loop.ll

## Purpose
This LLVM IR file is a focused Polly regression test for bound-check reporting for one loop. It drives Polly ScopInfo construction and `-polly-print-scops` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Invalid Context: [n] -> {  : n >= 101 }

## Important APIs/Data Structures
- IR entry point(s): `@foo(i64 %n, ptr %A)`.
- External or intrinsic declarations: `@exception(...)`.
- Important IR operations/data carriers: `phi` (1), `getelementptr` (1), `load` (1), `store` (1), `call` (2), `icmp` (2), `unreachable` (2).
- Debug metadata is present and is significant when diagnostics are checked against source lines or columns.
- The key negative data structure is Polly detection-failure state, surfaced through invalid-region messages or pass remarks.

## Control Flow
- Basic blocks visible in the file: `entry`, `for.cond`, `for.body`, `if.then`, `if.end`, `if.then.3`, `if.end.4`, `for.inc`, `for.end`.
- Branch structure includes unconditional branch to `for.cond`; conditional on `%cmp` to `for.body` or `for.end`; conditional on `false` to `if.then` or `if.end`; conditional on `%cmp2` to `if.then.3` or `if.end.4`; unconditional branch to `for.inc`; unconditional branch to `for.cond`.
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.
- Irregular CFG operations are intentionally present and are part of the legality or diagnostic signal.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`; `opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -disable-output < %s 2>&1 | FileCheck %s --check-prefix=AST`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.
- Declared callees/intrinsics must remain legal in the IR parser and must be classified consistently by Polly and LLVM analyses.

## Integration Points
- This file integrates with the Polly `ScopInfo` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It validates the ScopInfo model after detection, including domains, schedules, alias groups, bound checks, or non-affine access relations as printed by Polly.
- An invalid-region or remark check means this file guards rejection reasons as part of Polly user diagnostics.

## Risks
- Unreachable or irregular exit paths make region construction sensitive to CFG simplification and verifier assumptions.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -disable-output < %s 2>&1 | FileCheck %s --check-prefix=AST`
- The local FileCheck expectations assert: Invalid Context: [n] -> {  : n >= 101 }

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopInfo/BoundChecks/single-loop.ll` as requested.
- The file contains 86 line(s), 1 defined function(s), 9 labelled block(s), and 2 FileCheck expectation line(s).
