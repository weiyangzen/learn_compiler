# Research: sources/llvm-project/polly/test/ScopDetect/only_func_flag_regex.ll

## Purpose
This LLVM IR file is a focused Polly regression test for function filtering using a regular-expression only-function option. It drives Polly ScopInfo construction and `-polly-print-scops` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Function: f1 Region: %for.cond---%for.end Function: f2 Region: %for.cond---%for.end Function: g1 Region: %for.cond---%for.end Function: h

## Important APIs/Data Structures
- IR entry point(s): `@f1(ptr %sum)`, `@f2(ptr %sum)`, `@g1(ptr %sum)`, `@h(ptr %sum)`.
- Important IR operations/data carriers: `phi` (4), `load` (4), `store` (4), `icmp` (4).

## Control Flow
- Basic blocks visible in the file: `entry`, `entry.split1`, `entry.split`, `for.cond`, `for.end`, `entry`, `entry.split1`, `entry.split`, `for.cond`, `for.end`, `entry`, `entry.split1`, `entry.split`, `for.cond`, ... (20 total).
- Branch structure includes unconditional branch to `entry.split1`; unconditional branch to `entry.split`; unconditional branch to `for.cond`; conditional on `%cmp` to `for.cond` or `for.end`; unconditional branch to `entry.split1`; unconditional branch to `entry.split`; plus 10 more branch edge(s).
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly '-polly-only-func=f.*,g.*' '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.

## Integration Points
- This file integrates with the Polly `ScopDetect` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It is an early legality/profitability gate: the expected region acceptance or rejection constrains what later ScopInfo and code generation phases may see.

## Risks
- The main risk is accidental drift in Polly legality rules, ScalarEvolution normalization, or FileCheck text causing a false accept/reject signal for this focused regression case.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly '-polly-only-func=f.*,g.*' '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: Function: f1 Region: %for.cond---%for.end Function: f2 Region: %for.cond---%for.end Function: g1 Region: %for.cond---%for.end Function: h

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/only_func_flag_regex.ll` as requested.
- The file contains 130 line(s), 4 defined function(s), 20 labelled block(s), and 7 FileCheck expectation line(s).
