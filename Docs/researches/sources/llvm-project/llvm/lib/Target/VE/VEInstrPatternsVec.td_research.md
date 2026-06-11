# Research: sources/llvm-project/llvm/lib/Target/VE/VEInstrPatternsVec.td

Source group: `group-006601-4caf31f67c12`
Grouped report: `Docs/researches/groups/group-006601-4caf31f67c12_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VEInstrPatternsVec.td`
- Defines generic SelectionDAG-to-instruction patterns for VE vector operations and `VEC_*`-style nodes, separate from the intrinsic-specific VL matcher.
- Important symbols/configuration:
  - `repl_f32` / `repl_i32` patterns show how packed 32-bit values are duplicated into a 64-bit lane using shifts and `ORrr`.
  - direct mask load/store patterns map `load/store` of `v256i1` and `v512i1` to `LDVM*` / `STVM*`; the comment says non-frameindex cases use custom lowering instead.
  - multiclasses `vbrd_elem32`, `vbrd_elem64`, `extract_insert_elem32`, `extract_insert_elem64`, and their `patterns_*` wrappers factor repeated broadcast/extract/insert logic across element types.
  - `Mask_Binary` abstracts boolean mask ops (`ANDM`, `ORM`, `XORM`).
  - packing/unpacking rules cover `v256i1`/`v512i1` and `v256*.32`/`v512*.32`, mainly via `EXTRACT_SUBREG`, `INSERT_SUBREG`, `COPY_TO_REGCLASS`, and `VSHFvvil`.
- Dependencies visible here:
  - depends on SDNodes/pattern operators like `vec_broadcast`, `extractelt`, `insertelt`, `vec_pack`, `vec_unpack_lo`, `vec_unpack_hi`, `load`, `store`, `and`, `or`, `xor`
  - depends on VE register classes/fragments like `V64`, `sub_vm_even`, `sub_vm_odd`, `l2i`, `i2l`, `l2f`, `f2l`
  - depends on immediate transformers `LO7`, `LO7FP`, `ULO7`
- Integration role: this file captures reusable, non-intrinsic vector isel behavior for VE. It complements `VEInstrIntrinsicVL*.td` by handling generic DAG nodes, type shims, and packing semantics that arise outside explicit intrinsics.
- Risks:
  - the `vec_unpack_lo/hi` handling for masks vs 32-bit packed vectors uses opposite-looking odd/even conventions; this is a likely source of confusion.
  - `COPY_TO_REGCLASS` and `VSHFvvil` based pack/unpack rules depend on exact lane layout; backend changes in register interpretation would be fragile here.
  - the comment about mask load/store being partly pseudo-instruction-based and partly custom-lowered means behavior is split across TableGen and C++ lowering paths.
- Study notes:
  - This file is good for learning VE lane-layout conventions.
  - The multiclasses are the key abstraction: understand one expansion path and most element-type variants become mechanical.
