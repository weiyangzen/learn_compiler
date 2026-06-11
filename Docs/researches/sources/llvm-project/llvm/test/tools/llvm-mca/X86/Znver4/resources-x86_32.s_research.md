# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-x86_32.s

Source group: `group-007181-db90aa1de144`
Grouped report: `Docs/researches/groups/group-007181-db90aa1de144_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-x86_32.s`
Purpose: 32-bit-mode Znver4 test for legacy/mostly obsolete x86 instructions such as `aaa`, `aad`, `aam`, `aas`, `bound`, `daa`, `das`, `into`, `leave`, and `salc`.

Important symbols/configuration: unlike the other files, the `RUN:` line uses `-mtriple=i686-unknown-unknown`. The check table is striking: most legacy instructions are modeled as `100` uops, `100` latency, `25.00` throughput, and some are marked `HasSideEffects (U)`. Only `leave` and `salc` get compact real costs (`1` uop, `1` latency, `0.25` throughput); `leave` is `MayLoad`, `salc` is also flagged `U`.

Dependencies: same `llvm-mca`/`FileCheck` toolchain, but this file specifically depends on 32-bit decoding/printing behavior. Resource checks show the placeholder-heavy instructions consuming only the four ALUs in large equal slices.

Integration role: this looks like a safeguard for fallback or deliberately pessimistic modeling of rare legacy instructions under Znver4, plus a sanity check that ordinary modeled instructions (`leave`, `salc`) still behave reasonably in 32-bit mode.

Risks: the `100/100/25.00` pattern is likely a sentinel-style approximation rather than measured scheduling, so backend policy changes around unsupported or microcoded ops could rewrite much of this file. The unchecked distinction between “unsupported/pessimistic” and “real” modeling is the key maintenance risk.

Study notes: `bound` and `into` being marked `U` matters as much as their synthetic costs, because it affects how llvm-mca treats side effects. This file is useful for understanding how the test suite encodes “don’t optimize around this; model it as very expensive” behavior for legacy instructions.
