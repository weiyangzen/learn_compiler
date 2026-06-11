# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/conversion.s

Source group: `group-007074-3ad115aa8796`
Grouped report: `Docs/researches/groups/group-007074-3ad115aa8796_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/rvv/conversion.s`
- Purpose: catalog of RVV widening, narrowing, sign/zero extension, and int/float conversion instructions for performance-model input.
- Important symbols/config: repeated `vsetvli` setup with `tu, mu`; covers `vsext`/`vzext` by factors `vf2`/`vf4`/`vf8`, scalar-vector FP conversions like `vfcvt.*`, narrowing `vfncvt.*`, and widening `vfwcvt.*`.
- Dependencies/integration: uses vector sources/dests `v8` and `v16`; depends on RVV plus vector floating-point support because many forms convert between integer and FP element types.
- Risks/study notes: this file is especially sensitive to legal width/LMUL pairing, so the missing combinations matter; only instruction presence/shape is visible, not expected latency/output; good study axis is to separate exact-width conversions from widening/narrowing conversions because register grouping changes.
