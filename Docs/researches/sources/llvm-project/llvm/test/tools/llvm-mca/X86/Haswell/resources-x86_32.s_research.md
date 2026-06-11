# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-x86_32.s

Source group: `group-007115-537eedb7bb65`
Grouped report: `Docs/researches/groups/group-007115-537eedb7bb65_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-x86_32.s`

Purpose: validates Haswell modeling of legacy or unusual 32-bit-only/compatibility x86 instructions under `i686`, especially instructions with traps, implicit state, or poor modern performance.

Important symbols/configuration: `RUN:` uses `-mtriple=i686-unknown-unknown -mcpu=haswell -instruction-tables`. The set includes `aaa/aad/aam/aas`, `bound`, `daa/das`, `into`, `leave`, and `salc`. The checks mark several as `HasSideEffects (U)` and assign very large synthetic latencies (`100`) to obsolete instructions.

Dependencies/integration role: this is a narrow regression test for the 32-bit decoder/scheduler tables, ensuring ancient instructions are still recognized and given stable `llvm-mca` characteristics on Haswell.

Risks/study notes: many listed instructions are effectively legacy edge cases, so the test is sensitive to changes in how LLVM models unsupported/rare instructions. `bound` having many uOps but zero explicit resource-pressure attribution is worth noting when reading the model: the test cares about current printed behavior, not architectural realism.
