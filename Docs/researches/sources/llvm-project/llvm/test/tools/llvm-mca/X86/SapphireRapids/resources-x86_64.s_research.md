# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-x86_64.s

Source group: `group-007143-b4245c06f036`
Grouped report: `Docs/researches/groups/group-007143-b4245c06f036_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-x86_64.s`

Purpose: a generated `llvm-mca` regression test for Sapphire Rapids integer/core x86-64 instructions. It feeds a broad instruction corpus into `llvm-mca -instruction-tables` and locks down the reported micro-op count, latency, reciprocal throughput, load/store flags, side-effect flag, and per-port pressure.

Important configuration/symbols:
- `RUN:` fixes `-mtriple=x86_64-unknown-unknown -mcpu=sapphirerapids`.
- `CHECK` tables validate `#uOps`, `Latency`, `RThroughput`, `MayLoad`, `MayStore`, `HasSideEffects (U)`.
- Resource names are `SPRPort00`..`SPRPort11` plus `SPRPortInvalid`.
- Coverage is intentionally wide: ALU ops (`add*`, `sub*`, `adc*`, `sbb*`, `and/or/xor`), bit-test/bit-manipulation, shifts/rotates, string ops, I/O ops, system ops (`cpuid`, `rdmsr`, `wrmsr`, `invlpg`), atomics (`cmpxchg*`, `xadd*`, `xchg*`), and flag/string/loop instructions.

Dependencies/integration role:
- Depends on LLVM MC parsing, the Sapphire Rapids scheduling model used by `llvm-mca`, and `FileCheck`.
- Serves as a model lockfile: if scheduler tables, aliases, or instruction classifications change, this test detects it.
- The resource-pressure blocks validate not just headline timing numbers but port mapping consistency across many instruction forms.

Risks:
- Extremely brittle by design; any scheduler tweak or asm-printing normalization change can require mass regeneration.
- Alias normalization is visible in checks (`cbw` -> `cbtw`, `cwde` -> `cwtl`, `cdqe` -> `cltq`, `setnb` -> `setae`, etc.), so failures may come from printer changes rather than scheduling changes.
- Some outputs are surprising and worth treating carefully in reviews, e.g. `addq $7, %rdi` and `subq $7, %rdi` showing `0` uOps / `0.00` throughput in this model.
- `lock` memory forms often share the same pressure profile as unlocked forms here; if hardware modeling becomes more detailed, this file will churn heavily.

Study notes:
- Register-only ALU ops are mostly cheap and symmetric; memory forms add predictable load/store port usage.
- String/I/O/system instructions are the expensive outliers and are consistently marked `U`.
- Compare reg/mem/`lock` variants side by side; the file is organized to make those model deltas easy to inspect.
