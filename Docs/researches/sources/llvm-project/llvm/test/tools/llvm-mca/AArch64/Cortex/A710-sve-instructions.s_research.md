# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A710-sve-instructions.s

Source group: `group-007020-f1ba805517e0`
Grouped report: `Docs/researches/groups/group-007020-f1ba805517e0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/A710-sve-instructions.s`
Purpose: a focused `llvm-mca` regression ensuring `-mcpu=cortex-a710` uses the Neoverse N2 machine model for at least this SVE instruction.

Key symbols/configuration:
- `RUN:` uses `llvm-mca -mtriple=aarch64 -mcpu=cortex-a710 -instruction-tables | FileCheck`.
- Single probe instruction: `bext z0.b, z1.b, z31.b`.
- Checks assert `2` uOps, latency `6`, reciprocal throughput `2.00`, and N2-named resources (`N2UnitB`, `N2UnitD`, `N2UnitV1`, etc.), with actual pressure only on `N2UnitV1`.

Dependencies/integration role:
- Depends on A710 CPU selection/fallback wiring inside `llvm-mca` and on the N2 resource model names remaining stable.
- Acts as a guardrail for backend model selection, not broad SVE coverage: one opcode is enough here because the goal is to expose the chosen scheduling model.

Risks and study notes:
- Very narrow test surface: if `bext` still maps correctly while other SVE ops regress, this file will not catch it.
- Comment and checks are tightly coupled to the current fallback strategy; if A710 gets its own model later, this test should likely change rather than be force-fit.
- The strongest evidence in-file is the resource namespace itself: `-mcpu=cortex-a710` producing `N2Unit*` output is the intended assertion.
