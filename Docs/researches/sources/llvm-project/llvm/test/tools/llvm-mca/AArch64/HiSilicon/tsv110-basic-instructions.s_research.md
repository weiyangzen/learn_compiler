# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/HiSilicon/tsv110-basic-instructions.s

Source group: `group-007031-38646f077a81`
Grouped report: `Docs/researches/groups/group-007031-38646f077a81_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/HiSilicon/tsv110-basic-instructions.s`

Purpose: a large `llvm-mca` regression test for the AArch64 `tsv110` scheduling model. The `RUN:` line drives `llvm-mca -mtriple=aarch64 -mcpu=tsv110 -instruction-tables` and validates the emitted instruction info, resource usage, and per-instruction pressure with `FileCheck`.

Important symbols/configuration: the file is organized by ISA class comments, then raw AArch64 assembly covering integer ALU, shifts/extends, branches, FP ops, conversions, exclusive loads/stores, pair loads/stores, and addressing modes. The generated `CHECK` block records expected `#uOps`, latency, reciprocal throughput, `MayLoad`, `MayStore`, side-effect flags, declared TSV110 resources (`TSV110UnitAB`, `TSV110UnitALU`, `TSV110UnitFSU1/2`, `TSV110UnitLd0St`, `TSV110UnitLd1`, `TSV110UnitMDU`), total pressure, and pressure by instruction. It also captures assembler alias normalization visible in output, e.g. `bfi x4, xzr, #1, #6` checked as `bfc`.

Dependencies/integration role: depends on LLVM’s AArch64 assembler/disassembler aliases, the TSV110 machine model used by `llvm-mca`, `FileCheck`, and the autogeneration flow noted at top (`utils/update_mca_test_checks.py`). In the test suite it acts as a broad conformance snapshot for the TSV110 backend: if scheduling data, alias printing, or load/store classification changes, this file should fail.

Risks: very brittle by design. Any intentional tuning of TSV110 latencies, throughput, or port mappings will require mass regeneration. Because it mixes hundreds of cases into one file, failures can be noisy and hard to localize. Alias/canonical-print differences are a specific hazard, since checks are against rendered instruction text, not just metrics. Coverage is wide but mostly single-instruction; it does not validate longer dependency chains or dynamic interactions beyond per-instruction modeling.

Study notes: use this as a map of what the TSV110 model currently claims. Integer flag-setting variants often shift from `0.33` to `0.50` throughput; shifted/extended register forms frequently move onto `TSV110UnitMDU`-backed behavior with `1.00` pressure; integer divide and FP sqrt/divide stand out as long-latency anchor points; memory forms clearly separate pure loads, pure stores, exclusives, and pair forms by `MayLoad`/`MayStore` flags and load/store unit pressure.
