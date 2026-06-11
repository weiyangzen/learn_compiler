# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrFragments.td

Source group: `group-006622-2de9527bb29f`
Grouped report: `Docs/researches/groups/group-006622-2de9527bb29f_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrFragments.td`
- Purpose: defines reusable SelectionDAG type profiles, SDNodes, PatFrags, complex address patterns, condition-code leaves, immediate predicates, load fragments, and FP-stack helper fragments for the x86 backend.
- Important symbols/config: notable nodes here include `X86ccmp`, `X86ctest`, `X86brcond`, `X86retglue`, `X86call`, `X86NoTrackCall`, `X86tcret`, `X86fld`/`X86fst`/`X86fild`/`X86fist`, plus matching fragments like `X86ctestpat`, `loadi*`, `sextload*`, `zextload*`, `def32`, and the `X86_COND_*` leaves.
- Dependencies: this file underpins many `.td` instruction files in the manifest; it references target hooks/predicates like `selectAddr`, `shouldAvoidImmediateInstFormsForSize`, `checkTCRetEnoughRegs`, and x86-specific `X86ISD::*` DAG opcodes.
- Integration role: acts as the shared pattern vocabulary for instruction selection. Many later instruction defs match these nodes/fragments rather than raw generic DAG shapes.
- Risks: some fragments encode backend policy, not just syntax, such as load-promotion legality, immediate-size heuristics, or one-use/two-use constraints. Those policies can silently change matching coverage if edited.
- Study notes: use this as the glossary for the other `.td` files. When a later file references `X86ctestpat`, `i64immSExt32_su`, `loadi32`, or `X86fp_to_i32mem`, the semantics live here.
