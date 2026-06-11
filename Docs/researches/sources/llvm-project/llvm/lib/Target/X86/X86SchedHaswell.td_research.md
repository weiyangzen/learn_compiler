# Research: sources/llvm-project/llvm/lib/Target/X86/X86SchedHaswell.td

Source group: `group-006629-29def5a5d945`
Grouped report: `Docs/researches/groups/group-006629-29def5a5d945_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86SchedHaswell.td`
Purpose: Haswell scheduling model for LLVM X86, with explicit note that it also carries definitions for instructions not natively supported by Haswell because KNL reuses this model. It is both a microarchitecture description and a compatibility scheduling table.

- `HaswellModel` sets `IssueWidth = 4`, `MicroOpBufferSize = 192`, `LoadLatency = 5`, `MispredictPenalty = 16`, `LoopMicroOpBufferSize = 50`, `CompleteModel = 0`.
- Port topology mirrors Haswell’s 8-port design with `HWPort0`..`HWPort7` plus grouped resources like `HWPort23`, `HWPort237`, `HWPort0156`; `HWPortAny` again models a 60-entry unified scheduler.
- `ReadAdvance` differs from Broadwell for vector loads: `ReadAfterVecLd/XLd/YLd = 5/6/7`, so load-to-use tuning is slightly longer.
- `HWWriteResPair` is the main generator for register vs folded-load forms, just like Broadwell; most of the file builds around this abstraction.
- A large fraction of the file assigns generic X86 `Write*` classes to Haswell ports. Visible differences from Broadwell include some wider latencies, different port mixes, and explicit “Unsupported = 1” comments for ZMM/AVX-512-like forms that still need scheduling entries for KNL reuse.
- The file contains a substantial “Exceptions” block with helper `SchedWriteRes` classes (`HWWriteP0`, `HWWrite2P01`, etc.) and many `InstRW` overrides for opcodes that do not fit the generic write-class mapping.
- Haswell-specific special handling includes `HWFastADC0` plus `HWWriteADC`, modeling the immediate-zero optimization for certain `ADC/SBB ri8` forms via `MCSchedPredicate<CheckAll<...>>`.
- Zero-idiom modeling mirrors Broadwell: `HWWriteZeroLatency`, `HWWrite*ZeroIdiom*`, and `IsZeroIdiomFunction` annotate dependency-breaking idioms so the scheduler can model rename-based elimination.
- CMOV/SETCC variants with both Z and C flag dependencies are modeled with extra uops/latency through `HWCMOVA_CMOVBE*` and `HWSETA_SETBE*` variants.
- Integration role: this is a foundational X86 backend scheduling source that other models and consumers reuse indirectly; it depends heavily on generic backend definitions (`Write*`, `InstRW`, predicates, `X86WriteRes`, `X86FoldableSchedWrite`) not shown here.
- Risks: mixed goals make it harder to reason about accuracy, because unsupported instructions are intentionally modeled here for another CPU family; comments like `TODO: Why isn't the HWDivider used?` and commented-out write resources show known rough edges; the large exception table is brittle and regex-heavy.
- Study notes: separate “true Haswell” behavior from “compatibility entries for reuse.” For understanding, compare the generic top half against Broadwell, then inspect the Exceptions block for the cases that needed manual correction beyond the shared pattern.
