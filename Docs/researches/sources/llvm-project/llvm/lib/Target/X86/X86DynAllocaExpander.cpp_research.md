# Research: sources/llvm-project/llvm/lib/Target/X86/X86DynAllocaExpander.cpp

Source group: `group-006614-2c7f0fdf8ad5`
Grouped report: `Docs/researches/groups/group-006614-2c7f0fdf8ad5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86DynAllocaExpander.cpp`
- Pass that expands `DYN_ALLOCA_32/64` pseudos into concrete stack adjustment sequences, choosing among plain subtract, touch-then-subtract, or full probing depending on estimated stack safety.
- Key pieces are `getDynAllocaAmount`, `computeLowerings`, `getLowering`, and `lower`; the analysis walks CFG in reverse postorder, tracks a conservative “distance from last touched stack byte”, treats calls/push/pop as stack touches, respects target stack-probe size, and honors the `no-stack-arg-probe` function attribute.
- Study notes and risks: only constant `MOVri` allocation amounts are recognized exactly, arbitrary SP modifications force the analysis to “unknown”, and probe lowering delegates to frame lowering via `emitStackProbe`; x32 is handled explicitly by separating target bitness from pseudo width.
