# Research: sources/llvm-project/llvm/test/MC/X86/XOP-64.s

Source group: `group-006960-f22883c058db`
Grouped report: `Docs/researches/groups/group-006960-f22883c058db_research.md`

## `sources/llvm-project/llvm/test/MC/X86/XOP-64.s`
- Purpose: very large 64-bit encoder regression for AMD XOP-family instructions. It exercises scalar/vector forms like `vfrcz*`, `vpcmov`, `vpcomlt*`, `vpermil2*`, `vphadd*`/`vphsub*`, `vpmacs*`, `vpperm`, `vprot*`, `vpsha*`, and `vpshl*`.
- Important coverage: register-only, memory, absolute-displacement, indexed-address, positive/negative displacement, XMM/YMM width, and high-register encodings (`%xmm15`, `%ymm9`). The file is mostly checking exact opcode/VEX-XOP/ModRM/SIB bytes, not execution semantics.
- Integration role: protects `llvm-mc`’s X86 parser/encoder for legacy XOP encodings on `x86_64-unknown-unknown`, with `FileCheck` as the oracle.
- Risks/study notes: extremely repetitive and monolithic, so it is good at catching byte regressions but hard to maintain; there is a visibly truncated `CHECK` line near the first `vpmacsdd -64(%rdx,%rax,4)` case, which is a maintenance hazard.
