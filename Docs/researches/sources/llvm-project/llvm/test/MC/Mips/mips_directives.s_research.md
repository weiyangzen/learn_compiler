# Research: sources/llvm-project/llvm/test/MC/Mips/mips_directives.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips_directives.s`
- Purpose/coverage: directive behavior test covering `.ent`, `.abicalls`, `.frame`, `.mask`, `.fmask`, `.set noreorder/reorder`, `.set nomacro/macro`, `.set at=...`, symbol/register aliases via `.set`, `.gpword`, ISA switches, and DSP/DSPR2 feature toggles.
- Notes: This is a mixed parser/printer/encoder test; it verifies side effects such as delay-slot `nop` insertion under `reorder`, no insertion under `noreorder`, and correct re-emission of `.set` directives. Study note: it demonstrates that `.set` can rename registers/symbols (`STORE_MASK`, `FPU_MASK`, `$tmp7`) and immediately affect later parsing.
