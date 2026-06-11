# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kInstrInfo.h

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrInfo.h`
Declares the M68k instruction-info interface plus target-local helpers for condition codes and opcode classification. The `M68k::CondCode` enum, `GetOppositeBranchCondition`, `GetCondBranchFromCond`, `GetCondFromBranchOpc`, `IsCMP`, and `IsSETCC` must stay synchronized with TableGen definitions; `M68kInstrInfo` then exposes expansion hooks and stack/branch APIs used by the backend. Integration risk is duplication: condition mappings exist here and partially again in `.cpp`, so drift would directly break CFG analysis and branch synthesis.
