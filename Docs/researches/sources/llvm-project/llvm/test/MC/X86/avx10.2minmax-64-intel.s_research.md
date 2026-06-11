# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2minmax-64-intel.s

Source group: `group-006971-c89b096ea2bc`
Grouped report: `Docs/researches/groups/group-006971-c89b096ea2bc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2minmax-64-intel.s`
Purpose: Intel-syntax companion to the previous file, verifying the same AVX10.2 `vminmax*` instruction family under `-x86-asm-syntax=intel -output-asm-variant=1`.

Important symbols/configuration:
- Same mnemonic set and width coverage as the AT&T file, including `bf16/pd/ph/ps/sd/sh/ss`.
- Confirms Intel operand ordering, memory spelling (`xmmword ptr`, `ymmword ptr`, `zmmword ptr`, element-size `word/dword/qword ptr` for broadcasts), and `{sae}` placement.
- Uses identical expected byte sequences to prove syntax-front-end differences do not alter encoding.

Dependencies/integration:
- Depends on the Intel syntax parser/printer path in LLVM MC in addition to the shared X86 encoder.
- Acts as cross-syntax parity coverage for the same AVX10.2 TableGen/MC definitions.

Risks:
- Same duplication burden as the AT&T file; maintenance errors can leave one syntax behind.
- No explicit disassembler-only coverage; this is assembler output checked against pretty-printed asm.
- Broadcast and SAE placement are easy syntax-sensitive areas; the file only checks valid placements.

Study notes:
- Good reference for LLVM’s Intel spelling of AVX10.2 controls: destination mask comes immediately after the dest reg, while `{sae}` appears as a later pseudo-operand.
- The broadcast element size in Intel syntax makes the underlying data width explicit, which helps decode why identical EVEX structures differ across `bf16/ph/ps/pd`.
