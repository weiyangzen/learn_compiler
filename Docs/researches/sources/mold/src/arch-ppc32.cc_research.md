# Research: sources/mold/src/arch-ppc32.cc

Source group: `group-007378-b0601007302e`
Grouped report: `Docs/researches/groups/group-007378-b0601007302e_research.md`

## `sources/mold/src/arch-ppc32.cc`
- Purpose: PowerPC 32-bit backend for `mold`; emits PPC32 PLT/thunk code and applies/scans PPC32 ELF relocations.
- Important symbols: `write_plt_header`, `write_plt_entry`, `write_pltgot_entry`, `InputSection<E>::apply_reloc_alloc/nonalloc`, `scan_relocations`, `Thunk<E>::copy_buf`, plus `lo/hi/ha/high/higha` split helpers.
- Dependencies/config: templated on `E = PPC32`, uses `Context`, `Symbol`, `InputSection`, `EhFrameSection`, GOT/GOTPLT/PLT addresses, TLS base fields `tp_addr`/`dtp_addr`, and per-file `extra.got2`.
- Integration role: converts relocation scan results into `NEEDS_GOT`, `NEEDS_PLT`, `NEEDS_TLSGD`, `NEEDS_GOTTP`, `needs_tlsld`; generates PLT entries and range-extension thunks because PPC32 branch reach is limited and PIC lacks PC-relative data loads.
- Risks: many relocations are ABI-specialized around `.got2` and magic offsets like `-8`; unsupported relocations fall into `unreachable()`/fatal paths; `R_PPC_REL24` and `R_PPC_PLTREL24` silently thunk when out of range, so correctness depends on thunk address synthesis.
- Study notes: PPC32 PIC here is fundamentally GOT/GOTPLT-centric, not `%r30`-centric; PLT avoids per-object `%r30` state and instead recomputes addresses from the current PC.
