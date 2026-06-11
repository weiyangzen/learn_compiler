# Research: sources/llvm-project/llvm/lib/Target/VE/VEInstrIntrinsicVL.td

Source group: `group-006601-4caf31f67c12`
Grouped report: `Docs/researches/groups/group-006601-4caf31f67c12_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VEInstrIntrinsicVL.td`
- Hand-written front layer for VE VL intrinsic patterns. It contains the small set of bespoke patterns that do not fit the generator cleanly, then includes the generated file.
- Important hand-written patterns:
  - `int_ve_vl_pack_f32p` and `int_ve_vl_pack_f32a` build packed 64-bit values from 32-bit memory loads using `LDUrii`, `LDLZXrii`, `ORrr`, `MULULrr`, and constant materialization.
  - `extract_vm512*` / `insert_vm512*` use `EXTRACT_SUBREG` and `INSERT_SUBREG` with `sub_vm_even` / `sub_vm_odd` to split and reassemble `v512i1`.
  - `vmrgw` patterns add `i32` scalar forms by explicitly widening with `i2l`.
  - `vmv`, `lsv`, and `lvs*` patterns also bridge scalar width/type mismatches through `i2l` and `l2f`.
- Dependencies visible here:
  - depends on address fragments like `ADDRrii`/`MEMrii`
  - depends on subregister names `sub_vm_even` and `sub_vm_odd`
  - depends on machine ops such as `VMRGWrvml`, `VMVrvl`, `LSVrr_v`, `LVSvr`
  - includes `VEInstrIntrinsicVL.gen.td`, making this file the assembly point for all VL intrinsic patterns
- Integration role: this is the curated wrapper around the generated intrinsic matcher. It handles irregular cases and type/packing shims, then delegates the large regular surface to the generated include.
- Risks:
  - subregister odd/even mapping is easy to invert; these patterns are correctness-critical for `v512i1` packing.
  - the pack patterns encode constants and bit-layout assumptions inline; mistakes here would produce silently wrong packed values.
  - manual widening/narrowing (`i2l`, `l2f`, `f2l`) means these rules are sensitive to exact scalar interpretation, not just bitwidth.
- Study notes:
  - Start here before the generated file; it reveals the exceptions to the general intrinsic scheme.
  - The comments clearly separate “written by hand” from “automatically generated,” which is useful when tracing backend behavior.
