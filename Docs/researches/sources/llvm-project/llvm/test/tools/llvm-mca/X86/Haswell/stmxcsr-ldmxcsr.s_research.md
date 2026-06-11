# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/stmxcsr-ldmxcsr.s

Source group: `group-007115-537eedb7bb65`
Grouped report: `Docs/researches/groups/group-007115-537eedb7bb65_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/stmxcsr-ldmxcsr.s`

Purpose: targeted performance regression for a short MXCSR save/mask/reload sequence taken from PR48024, using `llvm-mca` timeline output instead of only static tables.

Important symbols/configuration: `RUN:` adds `-timeline -timeline-max-iterations=3`. The snippet is `stmxcsr`, immediate `movl`, dependent `andl` load, stack store, `ldmxcsr`, `retq`. Checks cover aggregate cycles/uOps, block throughput, instruction tables, resource pressure, per-cycle timeline, and average wait times.

Dependencies/integration role: this integrates scheduler data with `llvm-mca`’s timeline/dependency engine. It is not just checking instruction costs; it checks that the modeled dependency chain and queueing behavior for MXCSR memory traffic stay stable.

Risks/study notes: the interesting part is the stack-based producer/consumer chain: `stmxcsr` feeds `andl`, which feeds a store consumed by `ldmxcsr`, creating visible scheduler wait. Timeline assertions are more brittle than plain instruction-table checks because small scheduler changes alter queue timing and retire spacing.
