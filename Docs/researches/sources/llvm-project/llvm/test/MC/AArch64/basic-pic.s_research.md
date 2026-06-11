# Research: sources/llvm-project/llvm/test/MC/AArch64/basic-pic.s

Source group: `group-006751-9deda3e2bac2`
Grouped report: `Docs/researches/groups/group-006751-9deda3e2bac2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/basic-pic.s`

Purpose: a focused PIC relocation test for AArch64 ELF objects. It assembles to an object file, dumps relocations with `llvm-objdump -r`, and checks that symbol access patterns produce the expected relocation records.

Important symbols/configuration:
- `RUN:` uses `llvm-mc -filetype=obj` and `llvm-objdump -r`; this is about relocation selection, not instruction bytes.
- Functions under test:
  - `get_globalvar`: GOT-based access to `var`, then load the pointed-to word.
  - `get_globalvaraddr`: GOT-based materialization of `var`’s address.
  - `get_hiddenvar`: direct page+lo12 load of a hidden symbol.
  - `get_hiddenvaraddr`: direct page+lo12 address materialization of a hidden symbol.
  - `get_func`: GOT lookup of a function symbol.
- Data symbols:
  - `var`: global `.bss` object.
  - `hiddenvar`: `.hidden` global `.bss` object.

Dependencies/integration role:
- Depends on AArch64 ELF relocation lowering, PIC syntax operators (`:got:`, `#:got_lo12:`, `#:lo12:`), and objdump’s relocation printer.
- Verifies important integration rules:
  - default-visible globals use GOT relocations: `R_AARCH64_ADR_GOT_PAGE` + `R_AARCH64_LD64_GOT_LO12_NC`;
  - hidden symbols use direct page/lo12 relocations: `R_AARCH64_ADR_PREL_PG_HI21` plus either `R_AARCH64_LDST32_ABS_LO12_NC` or `R_AARCH64_ADD_ABS_LO12_NC`;
  - a function defined in the same file still needs GOT relocations under PIC, and the `adrp` must not be relaxed away.

Risks:
- This test is tightly coupled to ELF relocation naming and AArch64 PIC conventions; backend relocation policy changes will break it immediately.
- The `get_func` case guards against an easy optimizer mistake: treating a locally known function symbol as relaxable when PIC semantics still require GOT indirection.
- Hidden-visibility handling is subtle; using the wrong relocation family would still assemble but change linkage/runtime behavior.

Study notes:
- This file is a compact reference for when AArch64 PIC uses GOT indirection versus direct page-relative access.
- Compare `hiddenvar` and `var`: same basic access shape, different visibility, different relocation classes.
- The pairing of `adrp` with either `ldr/add` plus a specific low-12 relocation is the key pattern to remember.
