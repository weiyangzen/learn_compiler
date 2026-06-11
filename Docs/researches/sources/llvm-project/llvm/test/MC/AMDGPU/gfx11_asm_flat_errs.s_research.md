# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_flat_errs.s

Source group: `group-006765-dfda7ce0192c`
Grouped report: `Docs/researches/groups/group-006765-dfda7ce0192c_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_flat_errs.s`
Purpose: negative MC assembler coverage for GFX11 FLAT/GLOBAL/SCRATCH memory instruction forms. It checks that many opcodes newly valid on `gfx1100` are rejected on older GPUs (`tonga`, `gfx900`, `gfx1010`, `gfx1030`), and that GFX11-specific operand validation emits the expected diagnostics.

Important symbols/configuration: the `RUN:` lines drive `llvm-mc` with multiple `-mcpu` values and match stderr with `FileCheck` prefixes `VI-GFX9_10-ERR` and `GFX11-ERR`. The file exercises operand classes and modifiers rather than execution semantics: `offset:` bounds, `glc/slc/dlc` requirements, presence/absence of destination registers for atomics, invalid extra operands like `off`, `s0`, `s[0:1]`, `exec_hi`, and address-mode variants for `flat_*`, `global_*`, and `scratch_*` instructions.

Dependencies: relies on LLVM MC AMDGPU parser/validator behavior, precise diagnostic strings, and FileCheck line-relative matching via `[[ @LINE ]]`. It implicitly depends on target feature tables that distinguish GFX11 support from VI/GFX9/GFX10 support, plus instruction-specific rules for unsigned 12-bit FLAT offsets and signed 13-bit GLOBAL/SCRATCH offsets.

Integration role: this is a regression barrier for assembler diagnostics. If parser rules, operand typing, or subtarget gating change, this file should catch silent acceptance of malformed assembly or drift in architecture-specific support checks. It also documents the intended operand contract for several memory and atomic forms.

Risks: very brittle to diagnostic wording and operand grammar changes; a legitimate parser refactor can require broad updates. Coverage is wide but repetitive, so missing a newly introduced invalid form is still possible. The truncated expectation near `global_atomic_cmpswap_x2` (`error:` with no message body) suggests the test may intentionally accept only the existence of an error there, which is weaker than the rest of the file.

Study notes: useful patterns are the architectural split between “unsupported instruction” on older GPUs and operand-specific errors on GFX11, the distinction between atomics that must use `glc` versus must not use `glc`, and the separate offset domains by instruction family. Read this as a parser contract matrix, not as opcode encoding coverage.
