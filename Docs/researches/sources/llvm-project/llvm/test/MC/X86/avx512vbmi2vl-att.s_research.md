# Research: sources/llvm-project/llvm/test/MC/X86/avx512vbmi2vl-att.s

Source group: `group-006981-6e3ca01d22b0`
Grouped report: `Docs/researches/groups/group-006981-6e3ca01d22b0_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vbmi2vl-att.s`
- **Purpose:** MC assembler regression for AVX-512 VBMI2 VL encodings in AT&T syntax. It checks that `llvm-mc` prints the expected mnemonic and exact EVEX byte sequence.
- **Important symbols/configuration:** Single `RUN` line uses `llvm-mc -triple x86_64-unknown-unknown --show-encoding | FileCheck`. The file exercises `vpexpandb/w`, `vpcompressb/w`, immediate shift-double families `vpshldw/d/q` and `vpshrdw/d/q`, plus variable-count forms `vpshldvw/d/q` and `vpshrdvw/d/q`.
- **Coverage shape:** Tests both `xmm` and `ymm` VL forms, low and high registers (`xmm1`/`xmm21`, `ymm1`/`ymm21`), masked variants with `%k2`, register and memory operands, and displacement edge cases such as `268435456(...)` and `-536870912(...)`.
- **Dependencies:** Depends on LLVM’s X86 MC parser/encoder, EVEX encoding rules, mask-register parsing, and FileCheck string matching. The file itself is source-only; it does not rely on runtime execution.
- **Integration role:** This is a backend encoding lockfile for the VBMI2 VL feature set. It guards TableGen/assembler changes that could break opcode selection, EVEX prefix bits, tuple-type displacement compression, or operand ordering in AT&T syntax.
- **Risks:** The file is very repetitive and monolithic, so omissions are easy to hide. It is positive-only: it does not validate rejected forms, disassembly round-trips, or execution semantics. Some instruction families are heavily duplicated, which helps regression stability but raises maintenance cost.
- **Study notes:** The main opcode split is visible in the checks: `0x62` for `vpexpand*`, `0x63` for `vpcompress*`, `0x70-0x73` for shift families. EVEX byte changes clearly encode vector length (`0x08` vs `0x28`) and masking (`...0a` / `...2a` style changes), making this file useful for learning how LLVM maps VL + opmask state into EVEX bits.
