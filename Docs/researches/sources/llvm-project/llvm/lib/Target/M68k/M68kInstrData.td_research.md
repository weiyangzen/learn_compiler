# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kInstrData.td

Source group: `group-006526-2b570c5f78d1`
Grouped report: `Docs/researches/groups/group-006526-2b570c5f78d1_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrData.td`
- Purpose: TableGen definitions for data movement and frame-related instructions: `MOVE`, `MOVEQ`, `MOVEM`, CCR/SR moves, `LEA`, `LINK`/`UNLK`, stack pseudos, integer extend/truncate pseudos/patterns, and floating-point moves.
- Important symbols/configuration: `MxMoveEncoding` plus `MxMoveOperandEncodings` generate the wide addressing-mode matrix for move instructions. Important pseudos include `MOVI*`, `MOVSXd*`, `MOVZXd*`, `MOVXd*`, `PUSH*`, `POP*`, and `MOVM*_P`. `MxMoveSupportedAMs` defines the addressed mode set reused across many variants.
- Dependencies: depends heavily on shared type/operand/address-mode abstractions and on custom load/store patfrags like `Mxstoreloadi*_safe`. Floating move pieces use `FPS`, `FPC`, and special FP system-register bundles.
- Integration role: this file underpins most ordinary load/store/register-copy behavior and many legalization fallbacks. It is also how wrapper/global-address nodes, extension loads, MOVEM spills/restores, and FP register transfers eventually become real instructions.
- Risks: immediate-to-register moves intentionally go through pseudos and post-RA expansion, so correctness depends on later passes. MOVEM also relies on pseudo expansion because mask encoding needs physical registers. Safe memory-to-memory patterns exist specifically to reject unsafe chains, which hints at fragile interactions with call sequences or side-effecting loads.
- Study notes: start with `MOVE` and the pseudo move families, then the extend/truncate patterns, then `MOVEM` and CCR/SR transfer instructions. This file is the main “plumbing” layer beneath arithmetic/control lowering.
