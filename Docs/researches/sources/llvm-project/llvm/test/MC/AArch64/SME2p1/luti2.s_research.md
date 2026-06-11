# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/luti2.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/luti2.s`
Positive tests for `luti2` using `zt0` as the lookup-table source and `.h`/`.b` vector-list destinations of width 2 or 4. The harness includes `--no-print-imm-hex` on objdump, suggesting disassembly stability for decimal immediates matters here. Integration role is end-to-end coverage of new SME2p1 table-lookup tile instructions; risk is that only `zt0` is visible, so table-register variation is not exercised.
