# Research: sources/llvm-project/polly/test/ScopInfo/BoundChecks/two-loops.ll

## Purpose
This LLVM IR file is a focused Polly regression test for bound-check reporting for two loops. It drives Polly ScopInfo construction and `-polly-print-scops` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Assumed Context: [n] -> {  : n >= 101 }

## Important APIs/Data Structures
- IR entry point(s): `@foo(i64 %n, ptr %A)`.
- External or intrinsic declarations: `@exception(...)`.
- Important IR operations/data carriers: `phi` (2), `getelementptr` (1), `load` (1), `store` (1), `call` (2), `icmp` (3), `unreachable` (2).
- Debug metadata is present and is significant when diagnostics are checked against source lines or columns.

## Control Flow
- Basic blocks visible in the file: `entry`, `for.cond`, `for.body`, `for.cond.1`, `for.body.3`, `if.then`, `if.end`, `if.then.6`, `if.end.7`, `for.inc`, `for.end`, `for.inc.8`, `for.end.10`.
- Branch structure includes unconditional branch to `for.cond`; conditional on `%cmp` to `for.body` or `for.end.10`; unconditional branch to `for.cond.1`; conditional on `%cmp2` to `for.body.3` or `for.end`; conditional on `false` to `if.then` or `if.end`; conditional on `%cmp5` to `if.then.6` or `if.end.7`; plus 4 more branch edge(s).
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

## Risks
- Unreachable or irregular exit paths make region construction sensitive to CFG simplification and verifier assumptions.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -disable-output < %s 2>&1 | FileCheck %s --check-prefix=AST`
- The local FileCheck expectations assert: Assumed Context: [n] -> {  : n >= 101 }

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopInfo/BoundChecks/two-loops.ll` as requested.
- The file contains 97 line(s), 1 defined function(s), 13 labelled block(s), and 2 FileCheck expectation line(s).
