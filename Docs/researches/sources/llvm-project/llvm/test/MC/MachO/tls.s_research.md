# Research: sources/llvm-project/llvm/test/MC/MachO/tls.s

Source group: `group-006919-94d5407765a3`
Grouped report: `Docs/researches/groups/group-006919-94d5407765a3_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/tls.s`
Purpose: comprehensive TLS layout test for initialized TLS, zero-fill TLS, thread-variable records, relocations, symbols, and `MH_SUBSECTIONS_VIA_SYMBOLS`. Important symbols/configuration: `_c$tlv$init`, `_d$tlv$init`, `_a$tlv$init`, `_b$tlv$init`, exported `_a/_b/_c/_d`, undefined `___tlv_bootstrap`, `.tbss`, `.subsections_via_symbols`, and eight unsigned relocations in `__thread_vars`. Integration role: this is the main Mach-O TLS object-format coverage file; risk is any regression in section typing (`__thread_data`, `__thread_vars`, `__thread_bss`), relocation placement, symbol ordering, or dysymtab accounting.
