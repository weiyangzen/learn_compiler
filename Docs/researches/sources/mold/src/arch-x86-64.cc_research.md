# Research: sources/mold/src/arch-x86-64.cc

Source group: `group-007378-b0601007302e`
Grouped report: `Docs/researches/groups/group-007378-b0601007302e_research.md`

## `sources/mold/src/arch-x86-64.cc`
- Purpose: x86-64 backend covering relocations, GOT/PLT/TLS relaxations, CET/IBT-aware PLT generation, and post-link `endbr64` pruning.
- Important symbols: `write_plt_header/entry/pltgot_entry`, TLS/GOT relaxation helpers (`relax_gotpcrelx`, `relax_gottpoff`, `relax_tlsdesc_to_{ie,le}`, `relax_gd_to_{le,ie}`, `relax_ld_to_le`), relocation scan/apply methods, and `rewrite_endbr`.
- Dependencies/config: `E = X86_64`; uses `tbb::parallel_for_each`, CET/IBT policy via `ctx.arg.z_ibt`/`z_rewrite_endbr`, FS-based TLS (`tp_addr`/`dtp_addr`), and exact instruction-byte pattern matching for relaxations.
- Integration role: scan phase validates some relocation adjacency rules (`TLSGD`/`TLSLD` must be followed by call/GOT forms), sets GOT/PLT/TLS requirements, and apply phase aggressively rewrites instruction sequences to IE/LE/TLSDESC relaxations when safe.
- Risks: many optimizations depend on exact machine-code patterns; illegal or unexpected instruction sequences either disable relaxation or fatal; `rewrite_endbr` first pessimistically nops all global `endbr64`s, then selectively restores ones whose addresses are taken/exported.
- Study notes: this backend is both ABI and security aware; CET support is not bolted on only at PLT generation, it also drives whole-program control-flow marker cleanup.
