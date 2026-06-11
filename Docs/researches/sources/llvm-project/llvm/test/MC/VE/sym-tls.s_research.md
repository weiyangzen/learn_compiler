# Research: sources/llvm-project/llvm/test/MC/VE/sym-tls.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/sym-tls.s`
TLS General Dynamic relocation sequence test using `x@tls_gd_lo/hi` and `__tls_get_addr@plt_lo/hi`, followed by `bsic`. Dependencies are TLS relocation parsing, PLT relocations, and canonical call-sequence assembly. Role is important ABI/toolchain coverage for VE TLS codegen. Risk: any change in canonical PIC/TLS materialization will intentionally break this.
