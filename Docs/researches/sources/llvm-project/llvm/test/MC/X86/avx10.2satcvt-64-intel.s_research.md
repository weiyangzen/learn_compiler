# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2satcvt-64-intel.s

Source group: `group-006972-0d0c44fbc419`
Grouped report: `Docs/researches/groups/group-006972-0d0c44fbc419_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2satcvt-64-intel.s`
Purpose: MC-layer encoding test for 64-bit Intel-syntax AVX10.2 saturating convert instructions. The `RUN:` line drives `llvm-mc` with `-triple x86_64`, Intel syntax, and `--show-encoding`, then checks exact disassembly/byte output with `FileCheck`.

Important symbols/configuration:
- No functions or macros; the test body is a catalog of instruction forms.
- Instruction families covered here include `vcvtbf162ibs/iubs`, `vcvtph2ibs/iubs`, `vcvtps2ibs/iubs` and their truncating `vcvtt*` variants.
- Variants exercise vector widths `xmm/ymm/zmm`, masking `{k7}`, zeroing `{z}`, SAE/rounding modifiers where legal (`{rn-sae}`, `{rz-sae}`, `{sae}`), register/register, register/memory, and broadcast memory forms like `{1to8}`, `{1to16}`, `{1to32}`.
- Addressing probes include large positive displacements, negative displacements, scaled-index addressing, and RIP-relative broadcast loads.

Dependencies/integration role:
- Depends on LLVM MC’s X86 assembler/parser, EVEX encoder, pretty-printer, and FileCheck matching.
- Acts as a syntax-specific regression test for AVX10.2 sat-convert opcodes and EVEX bitfields in Intel syntax on x86_64.

Risks:
- Coverage is wide but purely encoding-oriented; it does not validate semantic execution.
- Because expected bytes are literal, any assembler syntax or formatting change can break the test even if instruction semantics stay correct.
- The file is long and repetitive, so omissions or copy/paste mistakes are easy to miss.

Study notes:
- The opcode progression is useful: `0x68/0x69/0x6a/0x6b` separate truncating vs non-truncating and signed vs unsigned destinations.
- EVEX P2/P3 byte changes clearly encode width, masking, zeroing, broadcast, and SAE/rounding.
- Memory tests intentionally hit compressed-displacement boundaries for different lane widths.
