# Research: sources/llvm-project/llvm/test/MC/ARM/basic-thumb2-instructions.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/basic-thumb2-instructions.s`
- Purpose: the main Thumb2 encoding regression suite for `thumbv7`/Cortex-A8, covering a very large surface of T32 instructions, aliases, IT-block behavior, and fixups.
- Important symbols/config: `.syntax unified`, `_func`, `CHECK`/`CHECK-BE`; validates immediate and shifted-register forms, PC/SP-relative addressing, literal pools, coprocessor ops, barrier aliases, DSP/media ops, predicated encodings, and fixups like `fixup_t2_uncondbranch`, `fixup_t2_condbranch`, `fixup_t2_ldst_pcrel_12`.
- Dependencies/integration: sits at the center of LLVM ARM MC coverage for parser choice, encoding selection, alias canonicalization, endianness, and feature-sensitive spellings; relies on `llvm-mc` and `FileCheck`.
- Risks/study notes: extremely dense and intentionally checks canonical printing, so many lines test parser normalization rather than source preservation; duplicated subsections (`SXTB/SXTH`, `SXTB16`, `SXTH`) suggest historical accumulation and make targeted edits easy to break.
