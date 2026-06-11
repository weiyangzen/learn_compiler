# Research: sources/llvm-project/llvm/test/MC/X86/MMX-64.s

Source group: `group-006956-cb265b4619dc`
Grouped report: `Docs/researches/groups/group-006956-cb265b4619dc_research.md`

## `sources/llvm-project/llvm/test/MC/X86/MMX-64.s`
- Purpose: large MC encoding regression test for x86-64 MMX instructions. It checks `llvm-mc -triple x86_64-unknown-unknown --show-encoding` output against expected bytes.
- Important coverage: scalar/system-like `emms`; MMX moves (`movd`, `movq`, `movntq`, `maskmovq`); arithmetic/packing/compare/logical ops; shuffle/shift forms with immediates; memory addressing variants including disp32 absolute, base, base+index, signed 8-bit displacements, and a few extended GPR cases (`%r13d`, `%r15d`) for `movd`.
- Integration role and study notes: this file exercises the X86 MC parser/printer and encoder across many opcode maps (`0F`, `0F 71/72/73`, etc.). Main risk is maintenance drift: the file is exhaustive but repetitive, so missing a new addressing/form variant is easy; use it as a catalog of how LLVM expects MMX encodings and operand order to print.
