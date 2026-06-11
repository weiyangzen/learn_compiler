# Research: sources/llvm-project/llvm/test/MC/X86/avx512vl_bitalg-att.s

Source group: `group-006981-6e3ca01d22b0`
Grouped report: `Docs/researches/groups/group-006981-6e3ca01d22b0_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512vl_bitalg-att.s`
- **Purpose:** MC encoding regression for AVX-512 BITALG VL instructions in AT&T syntax.
- **Important symbols/configuration:** Standard `llvm-mc --show-encoding` pipeline. The tested instructions are `vpopcntb`, `vpopcntw`, and `vpshufbitqmb`.
- **Coverage shape:** Covers `xmm` and `ymm` forms, register and memory sources, high registers (`xmm23`/`ymm23`), mask-controlled forms with `%k2`, and memory displacement extremes. `vpshufbitqmb` also verifies mask-register destination encoding (`%k1`) and optional writemask on that result.
- **Dependencies:** Relies on LLVM’s EVEX encoder, opmask parsing, tuple/displacement compression, and FileCheck byte matching.
- **Integration role:** This file isolates BITALG+VL support, which is useful because these instructions mix ordinary vector destinations (`vpopcnt*`) with mask destinations (`vpshufbitqmb`) and therefore hit different encoder paths.
- **Risks:** Coverage is narrower than the general AVX-512VL file and is positive-only. Visible tests do not explore zero-masking for `vpopcnt*`, zmm-width forms, or invalid operand combinations. `vpshufbitqmb` uses a small set of destination mask registers, so broader k-register variation is not exercised here.
- **Study notes:** The checks make the opcode split obvious: `0x54` for `vpopcntb/w` and `0x8f` for `vpshufbitqmb`. As in the other VL tests, EVEX length/mask bits are easy to infer from the `0x08` vs `0x28` and masked-byte transitions, making this file a clean reference for BITALG VL encoding patterns.
