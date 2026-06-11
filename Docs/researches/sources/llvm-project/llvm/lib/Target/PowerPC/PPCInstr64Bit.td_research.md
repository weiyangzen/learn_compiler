# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstr64Bit.td

Source group: `group-006548-219124b8b484`
Grouped report: `Docs/researches/groups/group-006548-219124b8b484_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstr64Bit.td`
- Purpose: defines PPC64 operands, instruction encodings, SelectionDAG patterns, pseudos, and aliases for 64-bit integer, branch/call, atomic, TLS/TOC, load/store, and some FP-support instructions.
- Important symbols/configuration: `tocentry`, `tlsreg`, `tlscall`, the `SHL64`/`SRL64` `SDNodeXForm`s, and pervasive predicates such as `IsPPC64`, `IsAIX`, `PCRelativeMemops`, `HasFPU`, `IsISA3_0`, and `HasExtDiv`.
- Call/branch coverage is extensive: `BLR8`, `BCTR8`, `BL8*`, `BCTRL8*`, `TCRETURN*`, `TAILB*`, plus AIX- and TOC-specific variants. These are the concrete instruction families the lowering layer targets for normal calls, no-TOC calls, return-masked calls, and tail calls.
- TLS/code-model support is explicit and late-expanded: `LDtoc*`, `ADDIStocHA8`, `ADDItocL8`, `GETtlsADDR*`, `ADDItlsgdLADDR`, `TLSGDAIX8`, `TLSLDAIX8`, `PADDIdtprel`, etc. The visible clobber sets and `Size = 8` annotations matter for branch selection and ABI correctness.
- Atomic support spans 64-bit and 128-bit: LL/SC primitives (`LDARX`, `STDCX`, `LQARX`, `STQCX`), custom inserter pseudos (`ATOMIC_*_I64`, `ATOMIC_*_I128`, `ATOMIC_CMP_SWAP_*`), and helper pseudos (`SPLIT_QUADWORD`, `BUILD_QUADWORD`, `LQX_PSEUDO`, `STQX_PSEUDO`).
- Load/store coverage shows the address-form split the lowering header prepares for: D/DS/X/DQ forms, update forms, TOC-entry pseudos, endian-reversing loads/stores (`LDBRX`, `STDBRX`), and pre-inc patterns that directly match specialized DAG nodes.
- Integration role: this file is the concrete machine-pattern half of `PPCISelLowering.h`. Nodes like `PPCcall`, `PPCtc_return`, `ForceXForm`, `PPCtoc_entry`, `PPCaddTls`, `PPCStoreCond`, and atomic/TLS intrinsics are expected to be formed by lowering or custom combines.
- Risks: heavy use of `isCodeGenOnly`, parser duplicates, post-RA/emit-time expansion pseudos, exact register constraints/clobbers, and AIX/PC-relative/TLS divergence mean small definition changes can silently break assembler parity, relaxation, or ABI behavior.
- Study notes: trace three clusters first: `BL8`/`BCTRL8`/`TCRETURN*` for call lowering, `LDARX`/`STDCX` plus `ATOMIC_*` pseudos for atomics, and `GETtlsADDR*`/`LDtoc*` for TOC and TLS materialization.
