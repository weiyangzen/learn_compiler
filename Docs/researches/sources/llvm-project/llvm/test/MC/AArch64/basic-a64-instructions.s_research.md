# Research: sources/llvm-project/llvm/test/MC/AArch64/basic-a64-instructions.s

Source group: `group-006751-9deda3e2bac2`
Grouped report: `Docs/researches/groups/group-006751-9deda3e2bac2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/basic-a64-instructions.s`

Purpose: a broad LLVM MC regression file for AArch64 assembler/disassembler coverage. It feeds `llvm-mc` with `-triple aarch64-none-linux-gnu -show-encoding -mattr=+v8a,+fp-armv8` and uses `FileCheck` to verify accepted syntax, emitted encodings, fixups, and canonical disassembly forms.

Important symbols/configuration:
- `_func` is just an anchor label; the file is effectively a catalog of instruction forms, not executable logic.
- The `RUN:` line fixes architecture features and requires encoding display, so this is testing MC parsing/printing, not codegen.
- `CHECK` lines validate exact bytes, relocation/fixup kinds, and alias behavior such as `cmn/cmp`, `neg/mneg/ngc`, `mov`, `tst`, `cset/csetm`, and preferred spellings for many bitfield and system instructions.
- Comments with `FIXME` document known non-canonical disassembly gaps, which are part of the test’s intent.

Dependencies/integration role:
- Depends on LLVM’s AArch64 MC layer, `llvm-mc`, and `FileCheck`.
- Exercises many assembler subsystems in one place: integer ALU, shifts/extends, immediates, bitfield aliases, branches and fixups, floating-point, load/store addressing modes, exclusive accesses, system instructions, `mrs/msr` system register name tables, and relocation syntax such as `:lo12:` and `#:abs_g*`.
- Also validates ABI/tooling-relevant details: exact opcode bytes, PC-relative fixups, GOT/LO12-style fixups, SP vs ZR register encoding behavior, and accepted system-register spellings.

Risks:
- Extremely dense and multi-purpose; a single MC printer/parser change can fail many unrelated checks and make triage noisy.
- Many checks intentionally allow alternate disassembly spellings via regex; that reduces brittleness but can also mask printer churn.
- Alias-heavy cases and SP/ZR edge cases are easy places for regressions because syntax and encoding semantics differ subtly.
- The long `mrs/msr` blocks are effectively a register-name database regression; they are high value but tedious to maintain when architecture tables evolve.

Study notes:
- Use this file as a reference map of “documented ARM syntax -> LLVM accepted syntax -> emitted bytes/fixup kind”.
- Pay attention to recurring edge patterns: `sp`/`wsp` vs `xzr`/`wzr`, shifted vs extended register forms, immediate range boundaries, post/pre-indexed addressing, and alias/canonicalization expectations.
- The file is especially useful when learning which behaviors live in the assembler/printer rather than later codegen or linker stages.
