# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-x86_32.s

Source group: `group-007084-2bd3853b7e99`
Grouped report: `Docs/researches/groups/group-007084-2bd3853b7e99_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-x86_32.s`
Purpose: 32-bit-mode Alder Lake `llvm-mca` test for legacy/obscure x86 instructions that are mostly unavailable or unusual in 64-bit-focused suites.

Important symbols/configuration: the `RUN` line switches to `-mtriple=i686-unknown-unknown`, making this a mode-specific test. Covered instructions are `aaa`, `aad`, `aam`, `aas`, `bound`, `daa`, `das`, `into`, `leave`, and `salc`. Checks include side-effect marking on `bound`, `into`, and `salc`.

Dependencies/integration role: this file ensures the scheduler and instruction tables remain defined for old 32-bit instructions on Alder Lake, and that `llvm-mca` can still produce deterministic modeling for them. `leave` is the only instruction here with a nontrivial memory interaction and multi-uop decomposition.

Risks: legacy instructions are common fallout points during backend cleanup because they are rarely exercised elsewhere. The `i686` triple is essential; a mode regression could silently invalidate instruction availability or formatting. The blanket `100` latency/`0.25` throughput used for many instructions suggests placeholder-like modeling, so any policy change for unsupported/slow legacy ops would churn the file heavily.

Study notes: most instructions here are modeled uniformly as very slow single-uop legacy operations, while `leave` stands out as a real decomposed instruction (`4` uops, load, multiple ports). This file is more about architectural coverage and stable reporting than fine-grained performance realism.
