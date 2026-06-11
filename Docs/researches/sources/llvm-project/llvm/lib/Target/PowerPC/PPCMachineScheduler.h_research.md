# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCMachineScheduler.h

Source group: `group-006555-23b6f09740f9`
Grouped report: `Docs/researches/groups/group-006555-23b6f09740f9_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCMachineScheduler.h`
- Purpose: declarations for PowerPC pre-RA and post-RA scheduler strategy subclasses.
- Important symbols:
  - `PPCPreRASchedStrategy` overrides `tryCandidate`.
  - `PPCPostRASchedStrategy` overrides `initialize`, `pickNode`, `enterMBB`, `leaveMBB`, and `tryCandidate`, plus a PPC-specific `biasAddiCandidate`.
- Dependencies:
  - Thin wrapper over `llvm/CodeGen/MachineScheduler.h`.
- Integration role: header-level hookup point used by target machine scheduling configuration.
- Risks:
  - No data members beyond inherited scheduler state; behavior is entirely in `.cpp`, so interface stability is straightforward.
- Study notes:
  - The overrides show intent to customize both region entry/exit and candidate choice, though most special behavior currently lives only in `tryCandidate`.
