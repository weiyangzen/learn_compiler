# Research: sources/llvm-project/llvm/test/MC/RISCV/fp-default-rounding-mode.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/fp-default-rounding-mode.s`
- Purpose: verifies default printed rounding modes for FP instructions using FP registers across `F`, `D`, `Zfh`, and `Zfbfmin`.
- Important symbols/config: `-M no-aliases` must print explicit `dyn` where that is the default; alias mode suppresses it. Some `fcvt` instructions intentionally default to historical `rne` and therefore print no explicit mode even in no-alias form.
- Dependencies/integration: relies on instruction definitions carrying default FRM semantics and on printer logic respecting them.
- Risks/study notes: the file’s main value is documenting the split between “default is dynamic rounding” and “historically encoded as rne and not printed.” That distinction is easy to regress in pretty-printers.
