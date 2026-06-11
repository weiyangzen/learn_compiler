# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AArch64/mattr.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/AArch64/mattr.s`
- Purpose: Tests disassembler feature defaulting on AArch64: with no `--mattr/--mcpu`, objdump should decode all known instructions; if either is specified, unsupported instructions should fall back to `<unknown>` or generic sysreg names. The instructions target feature-gated HBC, MTE, and RNDR decoding.
- Dependencies/integration/risk/study notes: Important symbols are only `_start`; important options are `--mattr=+all`, `--mattr=+v8a`, and `--mcpu=generic`. Study note: this file documents a non-obvious policy choice in disassembly feature selection.
