# Research: sources/llvm-project/llvm/test/MC/ARM/fdpic.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/fdpic.s`
Purpose: validates FDPIC-only relocations, ELF header tagging, and TLS FDPIC relocation kinds. Important configuration is `--fdpic` versus normal object mode; symbols `f`, `tls0`, `tls1`, `tls2` exercise `FUNCDESC`, `GOTFUNCDESC`, `GOTOFFFUNCDESC`, `tlsgd_fdpic`, `tlsldm_fdpic`, `gottpoff_fdpic`. Integration role is MC-to-ELF relocation emission and mode gating; main risk is ABI drift because this couples parser syntax, relocation numbering, and readelf formatting.
