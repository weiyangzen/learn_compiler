# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sb-sve-only.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld1sb-sve-only.s`
MC regression for SVE-only `ld1sb` forms that the file explicitly marks as illegal in streaming mode. `RUN` lines depend on `llvm-mc`, `llvm-objdump`, and `FileCheck`; coverage spans scalar+vector (`sxtw`/`uxtw`) and vector+immediate forms, and guards exact encodings, `instruction requires: sve` for plain/`+sme`, and `<unknown>` fallback without SVE decoding.
