# Research: sources/llvm-project/llvm/test/MC/VE/sym-tpoff.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/sym-tpoff.s`
Tests local-exec-style thread-pointer offset materialization with `x@tpoff_lo/hi` into `%s34`, then adds `%s14` (thread pointer). Dependencies are TPOFF relocation emission and register alias expectations. Role is VE TLS local-offset coverage. Study note: this is the simpler TLS counterpart to `sym-tls.s`.
