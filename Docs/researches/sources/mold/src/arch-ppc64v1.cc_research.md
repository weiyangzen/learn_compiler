# Research: sources/mold/src/arch-ppc64v1.cc

Source group: `group-007378-b0601007302e`
Grouped report: `Docs/researches/groups/group-007378-b0601007302e_research.md`

## `sources/mold/src/arch-ppc64v1.cc`
- Purpose: PowerPC64 ELFv1 backend, including ELFv1-specific function descriptor (`.opd`) handling in addition to relocations, PLT, TLS, and thunks.
- Important symbols: `ppc64v1_rewrite_opd`, `ppc64v1_scan_symbols`, `PPC64OpdSection::{add_symbol,collect_dynrels,copy_buf}`, `get_opd_section`, `get_relocation_at`, `get_opd_sym_at`, relocation/PLT/thunk methods.
- Dependencies/config: `E = PPC64V1`, uses `tbb::parallel_for_each` and `<algorithm>`; relies on `ctx.extra.TOC`, `NEEDS_PPC_OPD`, `NO_OPD`, function types `STT_FUNC`/`STT_GNU_IFUNC`, and `.opd` section contents/relocations.
- Integration role: rewrites compiler-produced `.opd` indirection back into normal function symbols, then rebuilds only needed output OPD entries; scan phase marks address-taken/exported functions so dynamic symbols and entry/init/fini point at descriptors, not raw code.
- Risks: `.opd` rewriting is brittle by design and fatal on malformed relocations; `R_PPC64_REL24` also patches a following NOP into `ld r2, 40(r1)` when PLT is used, so adjacent instruction layout matters.
- Study notes: this file is the clearest expression of ELFv1’s ABI complexity: function pointers are data objects, not code addresses, and TOC (`r2`) preservation drives most PLT/thunk design.
