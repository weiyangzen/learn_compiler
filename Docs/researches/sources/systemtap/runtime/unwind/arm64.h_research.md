# Research: sources/systemtap/runtime/unwind/arm64.h

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/runtime/unwind/arm64.h`
- Purpose: AArch64-specific unwind register mapping and frame capture.
- Important symbols: register table covers `regs[0..30]`, `sp`, `pc`; `arch_unw_init_frame_info()` can synthesize register state with inline asm when `regs == NULL`.
- Dependencies/config: assumes AArch64 `pt_regs` layout and uses inline assembly offsets directly.
- Integration role: architecture backend for the shared unwinder.
- Risks/study notes: the inline-asm synthetic frame path is marked `FIXME` and is fragile because it hardcodes structure layout assumptions.
