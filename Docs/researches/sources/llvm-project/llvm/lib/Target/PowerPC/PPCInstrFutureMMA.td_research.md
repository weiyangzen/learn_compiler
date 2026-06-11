# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrFutureMMA.td

Source group: `group-006549-676fceaee042`
Grouped report: `Docs/researches/groups/group-006549-676fceaee042_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrFutureMMA.td`
Purpose: adds ISA Future MMA-related instruction definitions, custom SelectionDAG nodes for 256/512-bit data movement into MMA accumulator structures, cryptographic/hash helpers, prefixed masked MMA variants, and aliases.

Important symbols/configuration:
- New SDAG type profiles/nodes:
  - `SDT_PPCInst512`, `SDT_PPCInst256`
  - `PPCInst512`, `PPCInst512Hi`, `PPCInst256`
  These model backend-only pack/unpack operations between paired VSX vectors and MMA accumulator-like values.
- Encoding helpers target accumulator layouts and prefixed mask-bearing forms: `XX3Form_AT3_XABp5_P1`, `XX2Form_AT3_XBp5_P2`, `XForm_ATB3`, `XX3Form_AT3_XAp5B6`, `MMIRR_*`, `XForm_AT3_T1_AB3`, `XForm_ATp2_SR5`, `XX2Form_AT3_XB6_ID2_E1_BL2`.
- Multiclasses generate large instruction families with systematic variants:
  - `DMR_UM_*` for unsigned multiply/accumulate shapes.
  - `DMR_BF16_*` / `DMR_F16_*` for bf16/f16 families.
  - `DMR_NEG_*` add sign-mode suffix families (`PP`, `PN`, `NP`, `NN`) by XOR-transforming opcode fragments.
- Prefixed MMA forms carry extra masks in the prefix (`XMSK`, `YMSK`, `PMSK`), using `PI<1, ...>` classes and specific bit allocations.

Dependencies/integration:
- Depends heavily on register classes specific to MMA and paired VSX: `dmr`, `dmrp`, `dmrrowp`, `wacc`, `wacc_hi`, `vsrprc`, `vsrc`.
- Uses `RegConstraint` for tied operands and early-clobber semantics, which is important for correct accumulator update behavior.
- Patterns connect PPC intrinsics such as `int_ppc_mma_dmxvi8gerx4*`, `int_ppc_dmsha2hash`, `int_ppc_dmxxshapad` to concrete instructions.
- Predicate gating is strict: nearly everything requires `[MMA, IsISAFuture]`, with masked prefixed variants additionally requiring `PrefixInstrs`.

Risks:
- Opcode-family generation is compact but opaque: the `!or`/`!xor` transformations encode semantic variants in bit patterns, so maintenance mistakes can replicate across whole instruction families.
- Early-clobber/tied-operand correctness is critical; these ops accumulate into large logical registers and are easy to mis-specify.
- Prefix masks are semantically meaningful and encoded across split prefix/main instruction words; decoding/printing bugs here would be subtle.
- The custom SDNodes (`PPCInst512*`, `PPCInst256`) are backend contracts rather than generic IR operations, so changes ripple into instruction selection and legalization.

Study notes:
- Start with the concrete extract/insert ops: `DMXXEXTFDMR512`, `DMXXINSTDMR512`, `DMXXEXTFDMR256`, `DMXXINSTDMR256`.
- Then study one multiclass expansion family end-to-end, e.g. `DMXVBF16GERX2` and its `PP/PN/NP/NN` plus prefixed `PM...` forms.
- The alias block is small but useful for understanding intended cryptographic semantics of the generic hash/pad instructions.
