# Research: sources/llvm-project/llvm/lib/Target/X86/X86AvoidTrailingCall.cpp

Source group: `group-006614-2c7f0fdf8ad5`
Grouped report: `Docs/researches/groups/group-006614-2c7f0fdf8ad5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86AvoidTrailingCall.cpp`
- Win64-specific post-RA cleanup pass that inserts `INT3` after trailing calls or into trailing empty blocks so the Windows unwinder never decodes into the next function/funclet and so terminal regular blocks are non-empty.
- Main logic is `UpdatedOnX86AvoidTrailingCallPass`; it only runs meaningfully when `MF.hasWinCFI()`, inspects blocks that end a function or precede EH funclet entries, treats only non-meta/non-pseudo instructions as “real”, and preserves CFG analyses in the new-PM path.
- Risks and study notes: deliberately conservative around pseudos because some expand to nothing; only addresses the documented trailing-call/empty-block invariants, with an explicit `FIXME` about possibly padding before `SEH_Epilogue`.
