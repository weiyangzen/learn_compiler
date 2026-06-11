# Research: sources/llvm-project/llvm/test/MC/X86/avx512f_vl-intel.s

Source group: `group-006978-d6541a5883ae`
Grouped report: `Docs/researches/groups/group-006978-d6541a5883ae_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx512f_vl-intel.s`
- Purpose: Intel-syntax MC regression test for AVX-512F VL encodings and pretty-printing. The `RUN` line drives `llvm-mc` with `-x86-asm-syntax=intel`, `-output-asm-variant=1`, and `--show-encoding`, then matches both disassembly text and exact bytes with `FileCheck`.
- Important coverage: `vcmppd`/`vcmpps` on `xmm`/`ymm` forms with immediate predicates, optional writemasks, memory operands, broadcasts (`{1to2}`, `{1to4}`, `{1to8}`), and compressed-displacement boundaries such as `2032/2048`, `4064/4096`, and matching negative limits.
- Important coverage: a very large gather/scatter matrix for `vgather*`, `vpgather*`, `vscatter*`, and `vpscatter*`, varying index vector kind (`xmm31` vs `ymm31`), scale factors, signed displacements, base/index combinations, and masked forms. This is strongly ABI/binary-tooling relevant because it asserts exact EVEX/ModRM/SIB/displacement encoding.
- Important coverage: conversion instructions across float/int families (`vcvtpd2ps`, `vcvtpd2dq`, `vcvtpd2udq`, truncating variants, `vcvtqq2ps`, `vcvtuqq2ps`, `vcvtps2pd`, `vcvtudq2pd`, `vcvtdq2pd`) for both register and memory sources.
- Dependencies/integration: depends only on the MC assembler/printer pipeline plus `FileCheck`; it is pure backend regression coverage, not runtime execution. The file’s role is to keep Intel parser, EVEX encoder, and assembly printer aligned.
- Risks/study notes: the file is heavily hand-enumerated and brittle to printer-formatting or encoding-table changes; it is strong on positive encoding coverage but has no negative diagnostics. One notable printer normalization check is `vextractps rcx, xmm17, 1` being checked as `vextractps ecx, xmm17, 1`, which documents operand canonicalization in the printed form.
