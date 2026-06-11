# Research: sources/llvm-project/llvm/lib/Target/X86/X86FixupInstTuning.cpp

Source group: `group-006615-7c974b242812`
Grouped report: `Docs/researches/groups/group-006615-7c974b242812_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86FixupInstTuning.cpp`
- Purpose: post-RA instruction-tuning pass that swaps already-correct instructions for universally equivalent alternatives with better throughput, latency, or code size on the current subtarget. It explicitly avoids semantic pattern-matching that is only conditionally valid.
- Decision model: `processInstruction()` computes profitability with `NewOpcPreferable()`, comparing scheduler-model reciprocal throughput first, then latency, then encoded size; if no data is available or values tie, a caller-chosen tie policy decides. This makes the pass subtarget/sched-model sensitive rather than rule-only.
- Major transform families in the visible code: `VPERMILPD/PS` immediates to `VSHUFPD/PS`, some memory `VPERMILPS` to `VPSHUFD` when no domain-delay shuffle penalty exists, `UNPCK*PD/PS` to integer-domain unpacks or `SHUFPD`, `VPBLENDW` to `VPBLENDD` when the mask scales cleanly, blend-immediate cases to scalar moves, shift-left-by-1 vector ops to packed add, and a specific `VPERMQ/VPERMPD ymm imm=0x44` duplication case to `VINSERT{I,F}128`.
- Dependencies/configuration: relies on `X86Subtarget`, `X86InstrInfo`, `X86RegisterInfo`, and `MCSchedModel`; some transforms require AVX2/AVX512 or `hasNoDomainDelayShuffle()`. `OptSize` influences a few replacements, but profitability is mostly performance-driven.
- Integration role: runs late after regalloc (`NoVRegs` required), mutating instructions in place by changing descriptors and operands rather than rebuilding full instruction streams. Both legacy and new PM forms preserve CFG analyses when changed.
- Risks/limits: transformations are opcode-by-opcode and operand-layout-sensitive; many lambdas assume immediate is the last operand and reuse existing operand ordering carefully. One helper, `ProcessShiftLeftToAdd`, returns `false` after mutating the instruction, which means the pass may underreport changes for those cases. The pass also trusts scheduler/size metadata availability and falls back conservatively when unavailable.
- Study notes: this file is best read as a curated list of x86-specific “always legal” opcode substitutions. The comments above each helper are high-value because they document the exact semantic equivalence constraints the pass is willing to encode.
