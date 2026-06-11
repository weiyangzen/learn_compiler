# Research: sources/systemtap/tapsets.h

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/tapsets.h`
- Central tapset-facing header: declares tapset registration, probe-group collection, common probe codegen helpers, BPF sorting/warning hooks, and a few shared utility types.
- Important symbols: `register_standard_tapsets`, `all_session_groups`, `common_probe_entryfn_*`, overloaded `sort_for_bpf(...)`, `warn_for_bpf(...)`, `path_remove_sysroot`, `generic_dpg<DP>`, `var_expanding_visitor`, `exp_type_dwarf`.
- Dependencies are explicit in includes: session/tree/elaboration/string interning/DWARF wrappers (`staptree.h`, `elaborate.h`, `stringtable.h`, `dwflpp.h`), so this header sits at the boundary between semantic analysis and probe/code generation.
- Risks/study notes: `exp_type_dwarf` stores a non-owning `dwflpp*`; comment warns about lifetime. `var_expanding_visitor` rewrites lvalues and function calls, so it is likely high impact for language semantics and subtle bugs.
