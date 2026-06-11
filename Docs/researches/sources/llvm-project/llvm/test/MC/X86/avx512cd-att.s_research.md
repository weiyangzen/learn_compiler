# Research: sources/llvm-project/llvm/test/MC/X86/avx512cd-att.s

Source group: `group-006976-2a0d96ea7cef`
Grouped report: `Docs/researches/groups/group-006976-2a0d96ea7cef_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512cd-att.s`
- Purpose: MC-layer golden test for AVX-512CD AT&T syntax at full `zmm` width. It verifies that `llvm-mc` emits the exact EVEX encodings for conflict-detection and leading-zero-count instructions.
- Important symbols/configuration: the only harness is `// RUN: llvm-mc -triple x86_64-unknown-unknown --show-encoding %s | FileCheck %s`. Checked instruction families are `vplzcntq`, `vplzcntd`, `vpconflictq`, and `vpconflictd`.
- Dependencies: relies on LLVM’s X86 MC assembler, EVEX encoder, AT&T parser, and `FileCheck` output matching. The test assumes canonical pretty-printing of operands and decorators.
- Integration role: exercises masking (`{%kN}`), zero-masking (`{z}`), memory operands, indexed addressing, broadcast forms (`{1to8}`, `{1to16}`), and compressed-displacement boundaries such as `4064/4096`, `-4096/-4128`, `1016/1024`, and `-1024/-1032`. It also stresses high register numbers like `zmm27`.
- Risks: purely golden-byte testing, so it catches encoding regressions but not semantic/runtime issues. The file is repetitive, which makes accidental copy/paste mistakes or stale expectations harder to notice.
- Study notes: compare `q` vs `d` forms to see tuple-size effects on broadcast counts and displacement limits. EVEX prefix byte changes cleanly reflect mask selection, zeroing, and broadcast enablement.
