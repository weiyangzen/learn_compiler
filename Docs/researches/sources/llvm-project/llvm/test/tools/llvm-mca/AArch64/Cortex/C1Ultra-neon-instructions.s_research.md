# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-neon-instructions.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-neon-instructions.s`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-neon-instructions.s/chunk-7af70f1b16a7-00001-of-00002_research.md` |
| 2 | 262144-493575 | `Docs/researches/chunks/sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-neon-instructions.s/chunk-7af70f1b16a7-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7af70f1b16a7-00001-of-00002`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-neon-instructions.s`

This is a generated LLVM lit/FileCheck test for `llvm-mca` instruction-table output on AArch64 `-mcpu=c1-ultra`. It validates scheduling-model data for a broad NEON/AArch64 SIMD instruction corpus by running:

```sh
llvm-mca -mtriple=aarch64 -mcpu=c1-ultra -mattr=+aes -instruction-tables < %p/../Inputs/neon-instructions.s
```

Purpose: ensure the C1 Ultra machine model reports expected uop counts, latencies, reciprocal throughput, load/store flags, side-effect flags, resource names, aggregate pressure, and per-instruction pressure for NEON instructions. The visible checks cover integer/vector arithmetic, logical ops, compares, AES, floating-point arithmetic/conversions, reciprocal/sqrt estimates, vector loads/stores, table lookups, shifts, saturating/narrowing ops, dot products, and element moves.

Important visible configuration/symbols:
- `# RUN:` is the lit test command.
- `%p/../Inputs/neon-instructions.s` is the shared assembly input being analyzed.
- `-mtriple=aarch64`, `-mcpu=c1-ultra`, and `-mattr=+aes` select the target, CPU scheduling model, and AES feature availability.
- `FileCheck %s` compares `llvm-mca` output against this file’s `# CHECK` directives.
- Resource names checked include `C1UUnitB`, `C1UUnitCME`, `C1UUnitD`, `C1UUnitFlg`, `C1UUnitL23`, `C1UUnitLS0`, `C1UUnitLS1`, `C1UUnitM0`, `C1UUnitM1`, `C1UUnitS0`-`S5`, and `C1UUnitV0`-`V5`.

Dependencies and integration role:
- Depends on LLVM test infrastructure: `llvm-mca`, `FileCheck`, and lit substitution `%p`.
- Depends on the external visible-by-reference input file `../Inputs/neon-instructions.s`; the checked instruction order mirrors that input.
- Integrates with LLVM’s AArch64 scheduling-model tests, specifically guarding C1 Ultra instruction scheduling metadata used by `llvm-mca`.
- The `update_mca_test_checks.py` note indicates the assertions are generated, so manual edits should usually be made by changing the model/input and regenerating checks.

Risks:
- Very brittle by design: any scheduling model change, formatting change in `llvm-mca`, instruction alias printing change, or input ordering change can invalidate many lines.
- Because the visible chunk includes only part of the file, the resource-pressure-by-instruction table is incomplete here; conclusions about the full test coverage should be limited to the visible instructions.
- The shared input dependency means failures may come from changes outside this file.
- Some rows mark `MayLoad`, `MayStore`, or side effects (`U`), so regressions can be semantic flags as well as timing/resource changes.

Study notes:
- Most simple vector ALU ops are checked as `1` uop, latency `2`, throughput around `0.17`, using the six visible vector units.
- Cross-domain scalar-to-vector `dup` from GPRs shows different pressure, notably on `C1UUnitM0` in the visible resource table.
- Loads use `C1UUnitL23` plus `LS0/LS1`; post-indexed forms add small integer/side resource pressure.
- Stores show `MayStore` and larger throughput for wider multi-register stores.
- Expensive FP ops stand out: visible `fdiv`/`fsqrt` have much higher latency and throughput than ordinary FP arithmetic.
- AES and polynomial multiply instructions are included because the run enables `+aes`.

### Chunk 2: `chunk-7af70f1b16a7-00002-of-00002`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Cortex/C1Ultra-neon-instructions.s`

This chunk is a partial view of an LLVM `llvm-mca` regression test for AArch64 Cortex C1 Ultra NEON instruction modeling. The visible content is almost entirely `# CHECK-NEXT:` expectations, validating the per-instruction resource pressure table emitted by `llvm-mca` for many NEON/SIMD instructions.

Important visible symbols and patterns:
- `# CHECK-NEXT:` lines indicate FileCheck-based golden output matching.
- Each row ends with an AArch64 instruction mnemonic and operands, preceded by resource-pressure numeric columns such as `0.17`, `0.25`, `0.50`, `1.00`, `1.33`, `2.67`, `8.00`, or `-`.
- Covered instruction families include:
  - Loads/stores: `ld3r`, `ld4`, `ld4r`, `st1`, `st2`, `st3`, `st4`
  - Arithmetic/multiply: `mla`, `mls`, `mul`, `pmul`, `pmull`, `smlal`, `smlsl`, `smull`, `umlal`, `umlsl`, `umull`
  - Moves/immediates: `mov`, `movi`, `mvni`, `mvn`, `orr`, `orn`, `umov`, `smov`
  - Narrowing/widening/rounding: `xtn`, `xtn2`, `shrn`, `rshrn`, `sqxtn`, `uqxtn`, `sqshrn`, `uqshrn`
  - Saturating and signed/unsigned ops: `sqadd`, `uqadd`, `sqsub`, `uqsub`, `sqabs`, `sqneg`, `suqadd`, `usqadd`
  - Reductions/pairwise ops: `saddlp`, `uaddlp`, `saddlv`, `uaddlv`, `smaxv`, `umaxv`, `sminv`, `uminv`
  - Permutes/table ops: `tbl`, `tbx`, `trn1`, `trn2`, `uzp1`, `uzp2`, `zip1`, `zip2`
  - Shifts: `shl`, `sshl`, `ushl`, `sshr`, `ushr`, `sri`, `sli`, `srshr`, `urshr`, `sqshl`, `uqshl`

Dependencies and integration role:
- This is test data for LLVM’s AArch64 scheduling/performance model, specifically exercised through `llvm-mca`.
- It depends on LLVM test infrastructure conventions: assembly input plus FileCheck output assertions.
- The resource numbers encode expected behavior of the Cortex C1 Ultra model; changes here should correspond to intentional scheduler model or `llvm-mca` output changes.

Risks:
- The test is highly brittle by design: formatting, column count, resource names/order, or small model changes can invalidate many lines.
- Because rows are dense and repetitive, accidental copy/paste drift is easy, especially for related instructions with different post-index forms.
- Post-indexed memory instructions visibly add extra resource pressure columns (`0.13` sequences), so load/store addressing mode changes need careful review.
- Large structured store/load instructions such as `st4` have much larger modeled pressure; these are likely sensitive to model table updates.

Study notes:
- Treat this as a golden-output regression file, not executable algorithmic code.
- The final instruction operand on each row is the anchor for understanding what behavior is being checked.
- Similar instruction variants often differ only by vector width, lane form, or post-index addressing; compare rows within families when updating the model.
- For model work, regenerate/check with the exact `llvm-mca` invocation from the unavailable file header rather than hand-editing many numeric columns.
