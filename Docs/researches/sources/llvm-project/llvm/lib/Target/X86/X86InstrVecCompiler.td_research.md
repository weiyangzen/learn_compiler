# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrVecCompiler.td

Source group: `group-006625-4f40bb393092`
Grouped report: `Docs/researches/groups/group-006625-4f40bb393092_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrVecCompiler.td`
- Purpose: provides compiler-only vector SelectionDAG patterns and pseudo-lowering helpers rather than concrete instruction definitions.
- Important symbols/config: extract/scalar-to-vector copy patterns; `subvector_subreg_lowering` for zero-index extract/insert via subregisters; `subvec_zero_lowering` for inserts into all-zero vectors using zeroing moves; `maskzeroupper` and a large set of AVX-512 mask widening/zero-extension patterns; `f128` load/store/bitwise-selection patterns choosing SSE/AVX/VLX variants.
- Dependencies: depends on many pre-existing register classes and instructions (`VR128`, `VR128X`, `VMOV*`, `KSHIFT*`, `KMOV*`, `COPY_TO_REGCLASS`, `EXTRACT_SUBREG`, `INSERT_SUBREG`) plus predicates such as `HasAVX512`, `HasVLX`, `HasBWI`, `HasDQI`.
- Integration role: improves instruction selection quality by replacing generic vector IR constructs with no-op subregister copies, zeroing moves, mask-register conversions, and preferred `f128` move/logic instructions.
- Risks: these are pattern-priority and target-feature sensitive rewrites, so subtle predicate mistakes can cause wrong-register-class selections or missed zero-extension assumptions. The mask-register section is especially dense and depends on upper-bit-zero reasoning.
- Study notes: read as a pattern cookbook. The subvector sections are valuable for understanding how LLVM avoids emitting real instructions when register-subregister relationships suffice.
