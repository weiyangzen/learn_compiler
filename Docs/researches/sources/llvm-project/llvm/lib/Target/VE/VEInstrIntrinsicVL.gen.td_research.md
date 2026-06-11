# Research: sources/llvm-project/llvm/lib/Target/VE/VEInstrIntrinsicVL.gen.td

Source group: `group-006601-4caf31f67c12`
Grouped report: `Docs/researches/groups/group-006601-4caf31f67c12_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VEInstrIntrinsicVL.gen.td`
- Auto-generated TableGen pattern file that maps `int_ve_vl_*` intrinsics onto VE machine instructions with `Pat<...>` rules. It is the bulk isel bridge for VE vector-length-aware intrinsics.
- The visible structure is highly systematic: most operations appear in register, immediate, masked, and passthrough forms. Common axes are:
  - address/immediate selection via `i64:$sy` vs `simm7:$I`/`uimm6:$N`/`uimm7:$N`
  - masked vs unmasked forms via `v256i1` or `v512i1`
  - passthrough vectors via trailing `v256f64:$pt`
  - explicit vector length via `i32:$vl`
- Important symbols/configuration:
  - `LO7` and `ULO7` encode signed/unsigned immediate packing into instruction operands.
  - `RD_NONE` and `RD_RZ` select floating-point conversion rounding modes.
  - `CC_*` constants drive floating-point mask-generation predicates.
  - Type conventions matter: many integer/vector intrinsics are represented through `v256f64` carriers, while masks use `v256i1` or `v512i1`.
- Coverage is broad: vector loads/stores/scatters/gathers, broadcasts, integer and FP arithmetic, comparisons, shifts, merges, mask ops, reductions, conversions, control-register ops, fences, and cache/prefetch variants. This suggests the VE backend exposes a near-1:1 intrinsic-to-instruction mapping for VL operations.
- Dependencies visible from the file:
  - relies on intrinsic names such as `int_ve_vl_vaddul_vvvl`
  - relies on instruction defs like `VADDULvvl`, `VLDrrl`, `VFMADDvvvl`, `VFMKLvl`
  - relies on operand classes and helper fragments defined elsewhere in VE TableGen files
  - is included by `VEInstrIntrinsicVL.td`
- Integration role: generated selection patterns keep the intrinsic ABI stable while letting SelectionDAG choose exact VE opcodes for register/immediate/masked forms without custom C++ lowering for each intrinsic.
- Risks:
  - width confusion between `v256i1` and `v512i1` is easy, especially in packed/pseudo-vector (`PV*`) families.
  - immediate handling depends on correct `LO7`/`ULO7` selection; signed/unsigned mixups would silently misencode.
  - operand order is repetitive and easy to break in the generator, especially for store/scatter/FMA forms where machine operand order differs from intrinsic order.
  - passthrough/mask semantics are encoded positionally; mismatches would cause wrong inactive-lane behavior.
- Study notes:
  - Read this as generated families, not individual hand-authored logic.
  - Compare one intrinsic family end-to-end, e.g. `vaddul`, `vfaddd`, `vfmk*`, to learn the naming scheme.
  - `PV*` names generally indicate packed/paired behavior and often switch to `v512i1` masks.
